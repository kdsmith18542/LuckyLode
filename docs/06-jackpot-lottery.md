# 06 — Jackpot Lottery Blocks + Lucky Pot (spec, rev 1.4)

**Status:** rev 1.0 (2026-10-10) froze the jackpot — the one consensus
change in doc 02 §2.4(1): a deterministic per-block lottery with
progressive payouts. No VRF machinery, no committee, no extra grind
surface. **Rev 1.1 (2026-10-13)** added the Lucky Pot (§6.6), the
genesis game-fund seed, and the 4%/1% levy split. **Rev 1.2
(2026-10-14)** makes the draws **pre-committable** (parent-hash ticket):
the rev 1.0 digest-based trigger forced claim pools to commit a
bonus-bearing coinbase before knowing the draw and withhold ~99% of
their finds — uneconomic at real odds, so the reserve could never pay
out. The payout math, caps, tiers, and levy are
unchanged. **Rev 1.3 (2026-10-21)** makes the prize fund real consensus
money and moves the Luckynode Draw from pool-side v1 into consensus
(§6.7) — stakers' game-layer income must not depend on any pool
(the pool is hashrate aggregation; users choose pool, wallet, or local
node). **Rev 1.4 (2026-11-28)** makes the Draw budget balance-aware:
`min(10% of trailing-epoch inflow + 2% of the fund balance + 1 LKYL,
fund balance)`, active at mainnet genesis and testnet h1,200 (epoch
400); earlier epochs replay the rev 1.3 inflow-only formula.

## 6.1 Trigger (pre-committable, no new cryptography)

A block at height `h` on parent `P` is a **jackpot block** iff:

```
draw = SHA256D(P.hash_internal || h_le32)          # uniform over 2^256
uint256_be(draw) < floor(2^256 / JACKPOT_ODDS),   JACKPOT_ODDS = 100
```

- The ticket is the **parent block's hash** mixed with the height — fixed
  before grinding. A pool knows the draw class of the next height at
  template time, builds the claim coinbase for that height, and **every
  find lands** (no withholding; the node validates the same formula).
- Exactly 1/100 of **PoW heights** (≈1/200 blocks at the 50/50 target),
  independent of difficulty: a fixed fraction of the full 256-bit space,
  so the odds never drift as hashrate moves.
  SHA256D mixing keeps the digest uniform even though PoW parents are
  target-bounded and PoS parents are not.
- Untargetable: `hashPrevBlock` is fixed by the parent's PoW. Grinding a
  parent whose child is a jackpot costs ~100 parent-blocks of work for one
  bonus (irrational). Jackpot heights are public ~60 s in advance — a
  countdown for the dashboard, not an exploit.
- PoW-only (locked 2026-10-13): PoS blocks never claim; the draw is
  defined for every height but consensus gates it to PoW blocks.

## 6.2 Money (levy-funded; cap overflow funds the Draw)

Per block, with base reward `R` (emission schedule, doc 04) and fees `F`:

| Param | Value |
|---|---|
| `LEVY_PERMYRIAD` | 500 (5% of `R + F`), split **4% jackpot reserve / 1% Lucky Pot** (§6.6) |
| `JACKPOT_BONUS_MULT` | 5 (bonus = `5 × R`, paid from reserve) |
| `JACKPOT_RESERVE_CAP` | `50 × R` (current `R`) |
| Normal block payout | `R + F − levy`; jackpot reserve `+= 4/5 of the levy` (up to cap); pot `+= 1/5` |
| Jackpot block payout | `(R + F − levy) + min(5R, reserve)`; reserve `−= paid bonus` |

Neutrality, corrected for the shipped PoW-only draw gate and the 4/1
split: at the 50/50 target, jackpots (1/100 of **PoW** blocks, 5R)
expect `0.5 × 0.01 × 5R = 0.025R`, while the jackpot slice is
`0.04(R+F)`. The ~`0.015R` structural excess over the 50·R cap is the
prize fund's long-run inflow (the 4% full flow is the 8,000-seed
startup phase). At 100% PoW the expected `0.05R` exceeds the 4% slice
and the 8,000 seed covers the difference; the pot's 1% is a separate
leg. The game layer is therefore not strictly neutral: the jackpot
overflow funds the Draw and the pot's cap overflow burns.

- **Genesis game-fund seed (rev 1.1):** the reserve and pot start seeded
  at height 0 from a consensus-locked game fund — jackpot **8,000 LKYL**
  (100 max-payouts at the 16 LKYL peak) + pot **1,000 LKYL** — ≈0.1% of
  year-one issuance, with no keys and no address: spendable only through
  the jackpot/pot payout rules (verifiable from genesis by any node). The
  seed front-loads game payouts into the launch window, where they reward
  launch miners proportionally to hash. Organic levy takes over as it
  drains.
- **Overflow:** levy that would push the reserve past the cap flows to the
  **prize fund** (§6.7). Before rev 1.3 the overflow was unspendable
  bookkeeping that pools tracked privately; rev 1.3 **credits** it to
  the consensus prize fund (it is the existing levy, not new supply),
  spendable only by Luckynode Draw claims. Fully traceable on the
  dashboard (doc 04 §4.2).
- **Reorgs:** reserve accounting reverts with blocks like any state. No
  special casing.
- **Replay-derivability invariant (added 2026-10-17, after two live
  incidents):** every consensus field this system adds to block-index
  state (reserve, drought/pity timer, pot, prize inflow) must be
  *rebuildable by replay* — a fresh reindex of the chain reproduces it
  byte-for-byte. Serialization/reload paths (e.g. `LoadBlockIndexGuts`)
  are consensus code, not plumbing: a field that survives in memory but
  not on disk (or vice versa) is a consensus bug. Same rule for the
  pool-side credit-once gates: no backfill, no guessing across gaps.
- **Worked example** (`R = 16`, `F = 2`): levy `0.9`; normal payout
  `17.1`; jackpot payout `17.1 + min(80, reserve)`.

## 6.3 Distribution (pool-side recommended rule — consensus pays the pool)

Consensus pays the whole jackpot amount to the block finder (coinbase).
Splitting is pool policy, with one **reference rule** all reference-pool
software implements and every pool MUST publish (transparency is the
anti-scam mechanism):

- **Solo miners keep everything** (hall of fame, doc 03 §3.5).
- **Pools:** bonus split over the last **2,000 accepted shares**
  (traditional PPLNS, `PPLNS_WINDOW_SHARES`), aggregated to payout
  identity first, weight per miner `w_i = sqrt(shares_i)`, per-miner cap
  of 25% of the bonus, and the capped excess **water-filled** (a fixpoint:
  capped miners lock, the remainder re-flows pro-rata until no cap is
  breached — not a single redistribution pass). Sub-linear by
  construction: splitting into 100 fake workers gains ~nothing; real
  small miners gain a lot. This is the reference rule the reference pool
  implements; a pool deviating from it MUST publish its own rule.
- **Pool-hopping:** the PPLNS window is the defense — arriving after a
  jackpot earns nothing from it, leaving forfeits future windows. No
  protocol change needed.

## 6.4 Spectacle & verifiability

- Anyone verifies a jackpot from header + target alone
  (`lm-pow::meets_target` against `T/100` — same helper, §6.1).
- Sidecar/explorer emits jackpot events (webhook + dashboard fanfare);
  draws are livestream-friendly by construction.
- Pools MUST display the active rule + live reserve balance; hiding either
  is a pool-listing delisting offense (reference pool directory policy).

## 6.5 Testnet gates (before mainnet)

1. Simulate ≥ 20,000 blocks: jackpot rate within **[0.5%, 2%]** (Poisson
   tolerance around 1%).
2. Reserve balance: within **±5%** of the value the 4/1 levy split
   replays to over the same window. (The original "neutrality"
   expectation — that the reserve hovers at a fixed point — predates
   the rev 1.2 split; with the pot leg taking a fifth of the levy the
   reserve trends to its own attractor, so the gate compares against a
   replayed reference, not a neutrality constant.)
3. Warm-up drill: reboot reserve to 0 mid-testnet, confirm thin early
   jackpots + recovery, no consensus faults.
4. Reference-pool split drill: publish a jackpot distribution with the
   §6.3 rule, verify sqrt/cap math against an independent implementation.

## 6.6 Lucky Pot (added rev 1.1, 2026-10-13)

A second, rarer stochastic sink beside the jackpot — jackpot = frequent +
small-ish, pot = rare + tiered. Same levy, independent draw, no new
issuance. Executable spec: `lm-rewards/src/pot.rs`; consensus:
`lucky_pot.h`; regression gate: the POT KAT.

- **Funding:** the 5% levy splits **4% jackpot reserve / 1% Lucky Pot**
  (`nLuckyReserve` beside `nJackpotReserve`).
- **Trigger:** a PoW height is a pot event iff
  `uint256_be(draw) < floor(2^256 / POT_ODDS)`, `POT_ODDS = 1000` (~0.1%
  of PoW heights, ≈0.05% of blocks at the 50/50 target), same
  pre-committable `draw` as §6.1. Tier = `draw mod 100`:
  **0–69 → 10%** of the pot; **70–94 → 25%**; **95–99 → 50%**. Floor 10%,
  never the whole pot.
- **Pity timer:** after **4,320 event-less blocks** (~3 days at 60 s) the
  next block takes the 10% floor, so the pot can't sit dead. Only pot
  events reset the counter — a jackpot win on a dry run leaves the
  drought counting (live-proven: block 643 paid a jackpot bonus while
  the drought kept counting toward the next pot event). Rationale
  for a scheduled-looking payout: the pot's inflow is a fixed levy
  fraction and its outflow is a fixed tier fraction of the *balance*,
  so a forced 10% grab is bounded — it cannot drain the fund, only
  truncate droughts; the alternative (folding the drought into the draw
  digest) would make the payout depend on future blocks and break the
  pre-committed-ticket property. PoW finders only, like every pot
  payout.
- **Cap + burn:** pot cap `200 × R`; levy that would exceed it is burned
  (unspendable by construction). The jackpot reserve's overflow instead
  feeds the prize fund (§6.2) — different valves for different funds.
- **Who can win:** draws are gated to **PoW finders** in consensus (the
  locked 2026-10-13 rule); PoS blocks never claim. The pity splash lands
  on the next finder regardless of the draw class. Stakers get their game-layer luck through the **Luckynode
  Draw**, a consensus epoch draw (§6.7 below) — the finder's prize is
  never diluted.
- **Testnet gates (extend §6.5):** ≥20,000 blocks with the pot event rate
  inside [0.05%, 0.2%], pity-timer firings as expected, and exact
  reserve/pot conservation (already KAT-pinned).

## 6.7 Prize Fund + consensus Luckynode Draw (added rev 1.3, 2026-10-21)

The stakers' game layer, promoted from pool-side v1 to consensus. The
draw is **identity-based, not stake-weighted**: tenure is the only
weight, so stake size does not change the odds. No pool, website, or
third party sits between an `ln-*` identity holder and their draw
tickets; pools become pure hashrate aggregation and may attach claims
like any other block builder.

### 6.7.1 The fund

- Third consensus fund on the block index (`nPrizeReserve`), alongside
  the jackpot reserve and the Lucky Pot.
- **Credited** every block with the slice of the 4% jackpot levy that
  the reserve cap rejects (≈1.5% of R at the 50/50 target; the full 4%
  flows while the 8,000-seed reserve is above cap — previously
  unspendable). No cap of its own: draws are the drain, and the
  per-epoch budget slice bounds outflow.
- **Genesis seed:** 1,000 LKYL at height 0, same consensus-locked
  pattern as the other game funds (no keys, no address; spendable only
  through draw claims). The mainnet seed value is finalized at the
  ceremony; the fund itself is active from genesis.
- **Debited** only by draw claims, exactly as claimed. Unclaimed
  budgets stay in the fund; the rev 1.4 2%-of-balance budget term pays
  them out over subsequent epochs (the fund stabilizes at ~45 epochs of
  inflow rather than accumulating without bound). Nothing vaporizes and
  nothing is burned.
- New conservation identity (extends §6.2):
  `miner + Δreserve + Δpot + Δprize + to_burn == R + F`, where the
  coinbase ceiling grows to
  `normal + jackpot bonus + pot splash + prize claim`.

### 6.7.2 Registration (LuckyID namespace — no new chainstate)

A luckynode is an **on-chain identity** in a reserved top-level
namespace: names beginning `ln-` (exact pattern enforced in identity
name validation; the prefix is reserved by the protocol, not by a
controller). Registering `ln-<yourname>@` **is** registration:

- **Payout address:** the identity's primary address.
- **Liveness (heartbeat):** any `updateidentity` for the name landing
  inside the window — the update height is the liveness signal, no
  content change required. The daemon/wallet send one per epoch. Liveness
  window: last update within one epoch. Identities already revert with
  reorgs by construction — zero new index machinery.
- **Tenure and weight:** first `ln-` registration height sets the
  tenure tier (1× <30d, 1.5× 30–90d, 2× ≥90d). From the stake-weight
  activation height the draw weight is the **staked value paying the
  identity's primary address** across the trailing epoch (the
  coinstake output, consensus-bound to the staker's source address)
  multiplied by that tier; a 1 LKYL floor applies, and an identity
  that did not stake in the window has no weight. Splitting coins
  across identities is weight-neutral (the same coins produce the same
  coinstakes), which is the sybil defense: the draw is the stakers'
  layer, as the game design states.
- **Sybil economics:** the registration and renewal fees are the cost
  of running a named node, not the draw defense. Weight follows stake,
  so a farm of zero-stake identities earns nothing; buying stake to
  farm simply earns the same share any staker of that size would.
  Minimum-age or fee-burn gates are unnecessary under stake weight and
  were rejected (they tax new honest users, not patient farms).
- **Eligibility at a boundary:** namespace identities with an identity
  output in one of the last `epoch` blocks of the branch being
  validated (registration, update or heartbeat — liveness and
  enumeration are the same scan) whose identity is live and unrevoked
  at the boundary, sorted by identity ID. The scan is branch-local,
  capped at 10,000 entrants, and does not consult the address index:
  a reorg cannot leak entrants from a competing branch, and cheap
  pay-to-identity outputs outside the window cannot inflate the set.
  At and after the stake-weight activation the entrant must also have
  staked at least 1 LKYL to its primary address in the window.

### 6.7.3 The draw (pre-committed, per epoch)

- Epoch `E` spans heights `[E·epoch, (E+1)·epoch)`; `epoch = 2880`
  mainnet (~48 h), 3 on testnet — unchanged from the v1 cadence.
- **Seed:** `SHA256D(blockhash((E−1)·epoch) ‖ E·epoch)` — the
  previous epoch's start-block hash plus this epoch's boundary height,
  fixed a full epoch before the draw. Same pre-commitment posture as §6.1: nothing to
  withhold, no grind surface.
- **Winner:** `u64(seed[..8]) % Σweights`, walked id-ascending — the
  exact v1 `draw_winner` math (mirrored in `lm-rewards::prize`), computed
  over the entrant set as of the boundary's parent state.
- **Budget (rev 1.4, 2026-11-28):**
  `min(floor(trailing-epoch prize inflow × 1000 / 10000)
  + floor(fund balance × 200 / 10000) + seed / 1000, fund balance)`.
  That is the 10% inflow slice (frozen — v1's
  `DEFAULT_LUCKYNODE_SLICE_BPS`) **plus a 2% balance slice** plus the
  fixed 1 LKYL/epoch seed release, capped at the fund. The balance
  term pays out the accumulated overflow: at a steady inflow the fund
  settles at `(1 − 10%) / 2% = 45` epochs (~90 days on mainnet) of
  inflow — a buffer for zero-inflow periods, not an unbounded reserve.
  The legacy inflow-only formula applies below the activation boundary —
  testnet h1,200 (epoch 400); mainnet and regtest activate at genesis, so
  they never use it. Zero inflow still pays the release; the slices scale
  with hashrate and the fund. No pity timer — the formula self-throttles.
  On testnet the 3-block epoch makes the balance term large relative to
  the inflow window: with the fund near 790 tLKYL the budget is ~17 tLKYL
  per epoch, so the fund drains over tens of epochs by design. Mainnet's
  2,880-block epoch is the intended economics. Every node must run a
  rev 1.4 build before h1,200 — the budget is consensus-validated, so an
  old node computes the legacy budget and rejects the larger claim.
- **Claim (directed, like the seed funds):** any block in epoch
  `E` may carry a coinbase output paying the **winner's registered
  primary-address script**, up to the epoch budget. `ConnectBlock`
  recomputes the winner from parent identity state and validates the
  script and amount — a computed pin, not a chainparams one.
  Credit-once per epoch. Whoever builds the block (pool, solo miner,
  staker, wallet) attaches it; it costs the builder nothing and pays
  the winner, so there is no withholding incentive.
- **Dedicated claim output (builder rule):** the directed-sum check
  counts every coinbase output paying the winner's script, so the claim
  must ride its own output. A builder whose normal payout already uses
  the winner's script (e.g. `-mineraddress` set to the registered
  primary address) skips the claim for that block instead of building a
  block validation will refuse; the budget stays available to another
  block in the epoch.
- PoS-mined blocks carry claims exactly like PoW blocks — the draw is
  the stakers' layer.

### 6.7.4 Gates and migration

- **KAT gate 7** (`lucky_prize_kat`): pure-math pins — fund
  transitions (credit/claim/rollover conservation across epochs),
  budget math, and winner-selection vectors, mirrored in
  `lm-rewards::prize` (Rust) and the C++ header.
- **Replay-derivability invariant (§6.2) applies in full:** the fund
  balance, per-epoch claim state, and the identity-derived entrant set
  must rebuild byte-for-byte from a reindex.
- **Migration:** testnet chain reset (new block-index fields), same
  procedure as prior resets. Pool-side prize ledger + draw loop are
  **deleted** (the pool attaches consensus claims from GBT advisories
  exactly as it does jackpot/pot). The luckynode daemon and wallet
  switch registration/heartbeat to identity RPCs; the pool's HTTP
  register/heartbeat/notarize routes retire (draws are self-verifying
  from chain state — notarization remains optional spectator
  evidence).
- **Entrant enumeration is branch-local (2026-11-28):** the draw scans
  the trailing epoch of the branch under validation for identity
  outputs instead of the address index (a cross-branch union), and
  fails closed — an unreadable block or more than 10,000 entrants
  produces no draw and no cached result rather than a partial one.
- **Stake-weighted draw (2026-11-29, H6):** from
  `nPrizeStakeWeightActivationHeight` (mainnet genesis, testnet 1,200,
  regtest 0) weight is the coinstake value paid to the identity's
  primary address in the window × the tenure tier, with a 1 LKYL
  floor; zero-stake identities are not entrants. The KAT gate pins the
  weight math and the Rust mirror; regtest can force tenure weights
  (`-lucky-prize-stake-weight=0`, test-only) so the draw-assembly suite
  keeps exercising the claim path with PoW blocks.
- **Pool consumer shipped (unit 3a):** the reference pool splices the
  node's exact `prizedraw` remaining to the winner's script (dedicated
  output, same collision skip as the internal miner), records claims
  third-party-only (outside the payout identity), and surfaces them on
  `/api/stats` + the dashboard. Pool-side prize money, the v1 draw
  loop/registry/routes, and `--luckynode*` flags are deleted;
  per-height prize inflow stays as the explorer's display feed.
- **Daemon + wallet shipped (unit 3c):** both drive the same
  node-RPC identity flows (commit → register → per-epoch heartbeat
  updates) through a shared `lm_luckynode::identity` module — no pool,
  no side-identities, no bonds. The Luckynodes tab shows the consensus
  draw (current epoch + winner), the last landed claim, and per-identity
  chain state. Testnet reset #5 + VPS redeploy DONE 2026-10-23 (consensus
  prize fund live: two exact draw claims spliced, credit-once holds).
