# 04 — Economics, Launch, Roadmap, Risks

## 4.1 Emission: fair + forever (anti-fade by construction)

- **No premine, no ICO** (non-negotiable for the narrative; TRTL lesson).
  The genesis seeds are consensus-locked balances with no keys and no
  spendable outputs: the **game-fund seed** (jackpot + pot, doc 06
  §6.2/§6.6) pays miners through the payout rules; the **prize-fund
  seed** (doc 06 §6.7) pays Luckynode Draw winners; the **faucet/dev
  reserves** (§4.2) pay capped operational claims. None of it pays
  insiders — every satoshi leaves only through the rules.
- **Emission schedule — LOCKED 2026-10-13** (60 s blocks, 1,440/day):
  - **Week 1 (blocks 1–10,080): linear ramp 0 → 16 LKYL/block.** Early
    miners earn in proportion to hash as the reward climbs — no block-1
    payout spike to front-run, no head start for insiders.
  - **Years 1–8: 16 LKYL/block, halving every 2 years** (16 → 8 → 4 → 2).
  - **Year 9 onward: a fixed 1 LKYL/block forever** (Monero-style tail).
    The tail is the single most important anti-fade mechanism: miners can
    never face a future of fees-only on a low-fee chain.
  - ≈31.6M LKYL over 8 years, +525.6k/year tail. **Testnet mirrors this
    schedule exactly**, so the ramp and halvings are exercised before
    mainnet.
- **Jackpot + Lucky Pot funding** (§3.2, doc 06): a 5% per-block levy,
  split **4% jackpot reserve / 1% Lucky Pot**; jackpots pay the PoW finder
  up to `5×R`, pot draws pay PoW finders tiered splashes (10/25/50%,
  pity-timer floor); jackpot-reserve overflow feeds the prize fund, pot
  overflow burns. The game layer never mints — it redistributes the
  existing levy. At the 50/50 target the jackpot's expected payout is
  ~2.5% of R, so the structural overflow into the prize fund is ~1.5%
  of R (the full 4% is the 8,000-seed startup phase); the Draw pays it
  to `ln-*` identity
  holders under the rev-1.4 budget
  `min(10% of trailing-epoch inflow + 2% of the fund balance + 1 LKYL,
  fund balance)`, which stabilizes the fund at ~45 epochs of inflow
  instead of letting it accumulate without bound. Activation is genesis
  on mainnet/regtest and testnet h1,200 (epoch 400); earlier epochs
  replay the legacy inflow-only formula, and every node must upgrade
  before h1,200.
- **Luckynodes** (docs/11 §11.6, doc 06 §6.7): on-chain `ln-*`
  identities whose heartbeats enter the consensus Luckynode Draw, paid
  from the prize fund — **never from inflation** and never through pool
  custody — so the 95% miner/staker payout is untouched; the Draw spends
  the 4% jackpot-levy overflow (redistribution, not new issuance).
- Fees: minimal anti-spam floor; no fee burns at launch (keep the economy
  legible while small).

## 4.2 Dev funding that doesn't break fair-launch trust

TRTL died partly of volunteer burnout. **Policy LOCKED 2026-10-13** (the
least-evil transparent mix; implemented in the reference software, with
the destination addresses still a pre-mainnet decision):

1. **Reference-miner dev fee 1%** (XMRig-norm): visible in logs,
   opt-out-able with a nag — transparency over coercion.
2. **Reference-pool fee slice 0.5pp** to a project multisig address
   (keyholders and address are a pre-mainnet decision; the code default
   is 0 until then), dashboard-traceable coin-for-coin.
3. **Treasury block share: OFF by default** (≤5%, governance-capped,
   sunsets unless renewed by community vote) — only if 1+2 underfund.
4. **Seed capital, not premine:** the faucet (100,000
   testnet) and the dev fund (50,000 testnet) start as consensus
   balances at genesis and pay out only through capped per-block
   coinbase claims to pinned addresses (faucet: any block; dev: every
   100th block). No spendable genesis outputs — the fair-launch story
   holds. Testnet pins: faucet `mxVc37AiDBhP4FcydkCu5AEZqgfMYy8hC9`,
   dev 2-of-3 `2NFdM6aq2Rtr444aGVrE9CZXLzZ2JF8dadE` (test keys;
   mainnet needs real keyholders + ceremony). Mainnet pins are empty
   until the ceremony — the rules are inert there, fail closed.

All funding addresses + spends on a public dashboard from day one. The
moment funding looks sneaky, the fair-launch story dies and so does the
coin. None of this touches the emission schedule (§4.1) or the game-fund
seed.

**Infrastructure neutrality (mainnet policy, LOCKED 2026-10-23):**
seed/bootstrap nodes and official-service hosts (pool, explorer, faucet)
do not participate in the game layer or staking on mainnet — no `ln-*`
identities registered from infra keys, no PoS minting from infra wallets
(`setgenerate` off, no stake UTXOs). They relay, serve, and publish; they
never win. Rationale: infrastructure winning draws or stake rewards
reads as insider dealing and no consensus rule can distinguish "the
team's node" from anyone else's, so this is enforced operationally at
launch (daemon off, keys never funded/registered) and verified by the
absence of identities and stake activity from infra addresses. Testnet
is exempt — the VPS luckynode there proved the full draw loop before
anyone else could play.

## 4.3 Launch sequence (fairness is the marketing)

1. **Public testnet** (4–8 weeks): resettable chain, faucet, competitions to
   break things, published post-mortems. No real value.
2. **Fair-launch countdown**: binaries + pools + guides published ≥2 weeks
   before block 1; genesis timestamp public; no friends-and-family head start.
   - **Rebrand checklist (must clear before countdown):** name/ticker/domain/
     socials secured + collision-searched; address version bytes and network
     magic distinct from Verus (cross-chain safety) — **done 2026-10-13**
     (prefixes 111/196, magic `LucT`, `LUCKYLODETEST`); user-facing string
     purge — **node/miner/pool done 2026-10-13; feature names done
     2026-10-14** (VerusID → LuckyID, doc 13); upstream license/copyright
     attribution in code + NOTICE file — **done**; genesis message written —
     **done** (mainnet pin + testnet's own genesis); name-the-algo contest
     concluded (doc 02 §2.2) — **done 2026-10-14** (**LuckyHash**, docs/13).
3. **Launch day = event**: live leaderboards, first-jackpot watch party,
   division signups open. Treat genesis like a game launch, not a deploy.
4. **Season 1 starts at block N** (e.g. 1 month in): divisions, streaks,
   badges live.

**Pre-mainnet engineering gates (added 2026-10-17; each traces to a live
testnet incident or a known gap):**

- **Divergence rule:** any consensus-adjacent fix lands on testnet *and*
  mainnet params in the same commit (the `fCoinbaseMustBeProtected`
  bug made all transparent payouts invalid on testnet while mainnet
  still inherited the wrong value). Keep one divergence table in the
  fork and make every entry justified.
- **Replay-derivability audit** (doc 06 invariant): every added
  consensus field rebuilds byte-for-byte from a fresh reindex;
  serialization/reload paths re-tested after any field changes.
- **Index-format versioning (added 2026-10-23):** consensus-adjacent
  indexes (address index, identity lookups) must carry a persisted format
  version; a binary/index mismatch forces a full reindex or refuses to
  start. A testnet datadir built by an older binary silently enumerated
  zero identities, so the node rejected valid prize claims and stalled
  until a full `-reindex`. `-reindex-chainstate` is not enough once the
  address/identity index drifts.
- **Node repo CI:** the fork gets its own build + KAT-gate CI (all eight
  KAT gates) before the countdown — consensus-critical code must not
  depend on one machine's build ritual. The weekly job also builds a
  clean tree and runs the draw-assembly regtest suite (identity draw
  path: claims, credit-once, reorg conservation, revocation, collision).
- **Archival validation (added 2026-11-27):** LuckyHash nodes refuse
  `-prune`. The Luckynode Draw resolves winner tenure through historical
  identity data; a pruned node would silently compute a different
  entrant set and fork away from archival nodes. Full `-reindex` (not
  `-reindex-chainstate`) remains mandatory after any index-affecting
  change.
- **Registry persistence decision — SUPERSEDED by the consensus cutover
  (doc 06 §6.7 rev 1.3):** registration is an on-chain `ln-*` identity
  and liveness is an identity update — no pool-side registry exists to
  persist, and the pool-era registry/draw loop is deleted.
- **Wallet signature-hash coverage — DONE 2026-10-17:** the
  self-custody signer now carries all three epochs (sprout legacy +
  ZIP-143 + ZIP-243, `lm-keys::zip243`), vector-pinned against the
  fork's own regenerated test set (45 transparent v3 vectors, every
  hash-type shape, `lm-keys/tests/zip143.rs`); the wallet picks the
  epoch from the node's upgrade status at build time. Live end-to-end
  proof lands when sapling activates (testnet h207500, mainnet h227520
  as of 2026-10-17) — until then the wallet keeps signing the sprout
  format the chain validates.
- **Default-port truth:** fresh-install defaults come from chainparams
  only (mainnet P2P 9270/RPC 9271, testnet P2P 19270/RPC **42253** —
  the flagless `-testnet` default, verified on a clean datadir, doc 13
  §13.3); per-install conf overrides are documented, never baked into
  software defaults.

## 4.4 Phased roadmap

| Phase | Scope | Exit gate |
|---|---|---|
| **P0 — Decision** (4–6 wks) | Fork eval (doc 02 options A/D), brand + rebrand checklist, PoW spec frozen ([doc 05](05-pow-algorithm.md) rev 1.0 ✓) | Written fork decision + frozen PoW params + vectors |
| **P1 — Testnet** | Forked node mining LuckyHash from block 1, reference Rust miner (`lm-pow`) + thermal scheduler, 1–2 ref pools (Stratum V1 proven on testnet; V2 framing in P2), wallets, faucet, miner bake-off (third-party ports) | Public testnet ≥8 weeks on frozen params, 1k+ miners, device-matrix benchmarks published (doc 05 §5.6 gate), third-party PoW review commissioned |
| **P2 — Mainnet + Season 1** | Genesis event, Android app beta, divisions/streaks/badges live, 3+ pools | Review clean (no open High/Critical), 10k low-end accounts; median day-90 retention tracked |
| **P3 — Mobile GA** | Thermal engine v1 (`lm-sched` policy, doc 07), overnight mode, iOS companion (wallet/spectate/faucet games) | Phone-division participation doubled vs S1 |
| **P4 — Depth** | Attestation-gated divisions, solo guides push, P2 optional treasury vote | Farm/spoof rate bounded; funding runway ≥18 mo |
| **P5 — PoW tuning future** | Parameter levers (`t_cost`/`m_cost`) per measured GPU/ASIC pressure | Benchmarks + review, or explicit keep-params call |

## 4.5 Honest risks

1. **Botnets.** Any CPU coin gets them. They add hashrate but poison the
   story and invite exchange/AV trouble. Mitigation: pool-side anomaly
   detection + clear ToS, no illusions of protocol-level prevention.
2. **Division spoofing by farms** (doc 03 §3.6). Bounded by sub-linear rewards
   + attestation; residual accepted in free tiers.
3. **Verus-core weight.** Big C++ base = slow iteration + audit surface.
   Mitigated by strangler-fig rule (doc 02 §2.1): consensus frozen except
   the allowlist.
4. **ASIC/GPU creep.** Written 90-day fork policy (doc 02 §2.2); monitor
   efficiency ratios quarterly.
5. **App-store policy.** Android only for mining; iOS gets honest
   non-mining roles. Never ship a "miner" that doesn't hash (Electroneum
   lesson).
6. **Exchange reality.** Small PoW coins struggle for listings; plan around
   DEX/atomic paths + tipping economy so the coin is *usable* before it's
   *listed*.
7. **Founder burnout (the TRTL killer).** Funding ( §4.2) + shared
   maintenance (multiple pool/client teams, seasonal cadence with breaks)
   are structural answers, not vibes.
