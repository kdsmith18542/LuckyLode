# 11 — Transactions & Staking: cheap, fast, anon, and the PoS hook

**Status:** design exploration opened 2026-10-11. Direction A
(Luckynodes) shipped as consensus (doc 06 §6.7); the remaining items
are exploration. Items marked **[consensus]** would need to enter the
doc 02 §2.4 allowlist before adoption; everything else is policy,
wallet, or sidecar work.

## 11.1 Ground truth (what the fork already gives us)

- 60 s blocks (doc 05), hybrid 50/50 PoW/PoS — **now decided to keep**
  (decided 2026-10-11).
- Verus/Zcash transaction model inherited: transparent txs + optional
  Sapling shielded txs, 2 GB-style memory considerations — but tx sizes are
  Zcash-lineage (larger than Bitcoin/Litecoin; shielded far larger).
- Fee policy in force (doc 04 §4.1): minimal anti-spam floor, no fee burns
  at launch.
- **LuckyID** (the identity/badges layer; user-facing rename of VerusID
  decided 2026-10-14, see doc 13), LuckyBridge (upstream PBaaS) inheritance potential — kept for
  later (deferred decision).

## 11.2 "Cheap" — policy, not a promise to Litecoin parity

Cheap means: low relay floor + no burns + no artificial scarcity. Concrete
floor values are a testnet decision, but the posture is: **fees exist to
stop spam, not to fund anything.** Publish honest fee guidance per tx type
(transparent vs shielded); shielded txs cost more because they are bigger —
say so in the wallet instead of hiding it.

## 11.3 "Fast" — honest UX, no fake finality

There is no InstantSend and we do not invent one (see §11.5: the classic
masternode features are either inherited or redundant). What "fast" can
honestly mean:

1. **60 s blocks** with PoS making many blocks land faster than that on
   average under steady stake diversity.
2. **0-conf policy** for small values: wallet-enforced cap, progressive
   disclosure ("unconfirmed", cap shown), rely on no-RBF-style discipline
   inherited from the fork where available. Documented risk, never hidden.
3. **Status honesty** in the dashboard: unconfirmed ≠ settled, and the UI
   never implies otherwise.

Anti-goal: "express relay" theater — relaying announces nothing; promising
finality we can't deliver is the Electroneum mistake in another costume
(doc 01).

## 11.4 "Anon" — inherited, optional, no new crypto

Sapling shielded txs are inherited and battle-tested. Design decisions that
follow (all wallet/app layer, no consensus):

- Wallet default visibility per amount tier (small payments default
  shielded is the candidate; large/value-storage txs user-chooses).
- Mining payouts to shielded addresses: supported post-fork where the
  upstream plumbing allows; verify in P1.
- Keep privacy **optional and standards-based**. No ZK scope creep (README
  non-goals). Exchange compatibility note: "anon coin" positioning invites
  delistings; optional privacy + transparent rail keeps options open.

## 11.5 Masternodes: why classic ones are the wrong tool here

Dash-style masternodes exist for four jobs: InstantSend, PrivateSend,
governance, node rewards. Map them onto this fork:

| Masternode job | Verus-lineage equivalent | Verdict |
|---|---|---|
| InstantSend | none | We do not fake finality (§11.3) |
| PrivateSend (CoinJoin) | Sapling shielded txs | Redundant and worse |
| Governance | community process (doc 04) | Keep it out of protocol for now |
| Node rewards | VerusPoP staking already pays | Duplicate |

So a classic masternode adds nothing but a second reward claimant. If
"masternode" enters this project, it must be for a **job that doesn't
exist yet** — and the game layer (doc 12) is exactly where such jobs live.

## 11.6 Two candidate PoS extensions (the "cool unique" part)

### Direction A — Luckynodes (service nodes for the game layer)

**Shipped as consensus (doc 06 rev 1.4 §6.7); what follows describes
what is live plus what remains optional.** A luckynode is an on-chain
identity in the reserved `ln-` LuckyID namespace — registering
`ln-<yourname>@` **is** registration. No bond, no escrow (the pool-era
refundable bond is retired — identity fees are the non-refundable
Sybil cost), no pool, no side-identities:

- **Payout:** the identity's primary address, paid by directed
  coinbase claim.
- **Liveness:** one `updateidentity` heartbeat per epoch (daemon and
  wallet both drive the same node-RPC flow); latest update within one
  epoch keeps the node eligible. Tenure tiers weight the draw
  (1× <30d, 1.5× 30–90d, 2× ≥90d).
- **The draw:** pre-committed per epoch from the previous epoch's
  start-block hash, winner walked id-ascending over tenure weights,
  budget = `min(10% of trailing-epoch prize inflow + 2% of the fund
  balance + 1 LKYL, fund balance)` (rev 1.4; legacy inflow-only below
  the testnet h1,200 activation), credit-once. Any block builder attaches
  the claim; PoS-mined blocks claim exactly like PoW blocks.

Economics: paid from the **consensus prize fund** (third fund on the
block index, fed by the jackpot-levy cap overflow, genesis-seeded —
spendable ONLY by draw claims), never from inflation. No pool, website,
or third party sits between an `ln-*` identity holder and their draw
tickets.

Still optional / sidecar (not consensus, not built): on-chain
**notarization** of draw results as spectator evidence (draws are
self-verifying from chain state), **attestation relay** (doc 03 §3.6),
and **index service** for leaderboard/season state. These keep the P3
exploration charter below — build them only if the game layer proves
retention and needs decentralized trust.

### Direction B — Season stakes (governance-lite)

Lock stake for a 4–8 week season → earn a season-reward share (for uptime, not
for size alone — from an explicitly-funded season pot, NOT the consensus
prize fund, which is spendable only by Luckynode Draw claims per doc 06
§6.7) + one vote on **season presentation parameters** (prize
splits within published bounds, event themes, schedule). No consensus
parameters, no protocol governance — and say so loudly to avoid
vote-buying theater.

Why it's interesting: staking becomes season participation; the
"mine→stake→play" loop closes without any wagering. Low legal surface,
mostly sidecar.

**Recommendation:** B ships with Season 1 (cheap, safe, closes the loop).
A gets a P3 exploration charter — only if the game layer proves retention
(doc 01 success criteria) and needs decentralized trust. Do not build
luckynodes before the game is fun.

## 11.7 Decision points

| Question | Owner | When |
|---|---|---|
| Relay fee floor values + shielded guidance | P1 testnet | before public testnet |
| Wallet privacy defaults per amount tier | app design | P2 |
| Season stakes adoption (Direction B) | founder | before Season 1 |
| Luckynode charter (Direction A) | founder | P3, retention-gated |
| Any [consensus] promotion | doc 02 allowlist + review | per item |
