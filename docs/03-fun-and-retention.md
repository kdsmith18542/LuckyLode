# 03 — Fun & Retention: The Excitement Layer (core differentiator)

Mining dies when it becomes invisible background process with dust payouts.
This doc designs mining as a **game with seasons, divisions, streaks, and
jackpots** — most of it *without* consensus changes (pool-side + sidecar),
so it ships fast and iterates faster.

> **Update 2026-10-17:** the first-party casino that was
> briefly specified in doc 14 is **withdrawn** — tech-debt and risk outweigh
> the upside, and the crate/deployment are removed. The "no-wager" posture of
> this doc stands absolute again: the excitement layer is mining divisions,
> streaks, jackpots, the Lucky Pot, and the Luckynode Draw only.

## 3.1 Design principles

1. **A phone must be able to win something weekly.** If all rewards scale
   linearly with hashrate, EPYC owners take everything and phones churn.
   Non-linear rewards (lotteries, streaks, divisions) fix this.
2. **Never fake work.** Every reward must trace to verified shares/blocks.
   (Electroneum/Pi lesson.)
3. **Separate the competitions.** Phones don't race servers; they race
   phones. Divisions by device class.
4. **Seasons, not infinity.** 4–8 week seasons with resets keep newcomers
   from facing a 3-year leaderboard they'll never climb.
5. **Spectacle is a feature.** Public draws, live leaderboards, draw
   livestreams — witnessing wins retains more than winning does.

## 3.2 Block lottery (the one consensus change — port of a proven idea)

Every PoW block is a deterministic lottery ticket fixed before the find:
`draw = SHA256D(parent hash ‖ height)` — no VRF machinery, the parent's
PoW *is* the ticket, so a pool can advertise the exact bonus before it
commits a coinbase.

> **Full frozen spec: [doc 06](06-jackpot-lottery.md) rev 1.4.** Summary:
> jackpot iff `draw < 2²⁵⁶/100` (~1% of PoW heights); 5% per-block levy
> split 4% jackpot reserve / 1% Lucky Pot; jackpot pays base + up to
> `5×R` bonus (levy-funded; the ~1.5% cap overflow funds the Prize Fund,
> while the 8,000-seed startup phase passes the full 4%; reserve-capped);
> pot splash `draw < 2²⁵⁶/1000` with tiered draws (10/25/50%) and a
> 4,320-block pity timer; pot cap-overflow burns, reserve overflow feeds
> the consensus prize fund (§3.3); **PoW-finder-only** — PoS blocks never
> claim (stakers get the Luckynode Draw instead, doc 06 §6.7 — consensus
> since rev 1.3, budget rev 1.4, no pool required); pools split
> progressively (sqrt-weight, 25% cap, PPLNS window), solo miners keep
> everything.
> Pool dashboards celebrate draws loudly — spectacle is specified in
> doc 06 §6.4.

## 3.3 Device-family divisions (pool-side first, consensus only if forced)

Divisions are by **declared device family, policed by observed rate**
(self-declared + statistically policed, see §3.6). When a miner
connects it declares its family in the agent string (V1 subscribe
agent; V2 `SetupConnection.vendor` carries the configured agent
verbatim): `android`/`mobile`/`arm` → phone, `opencl`/`gpu` →
discrete GPUs, `cpu` → CPUs. The pool reads the label and checks it
against the miner's trailing-24h rate:

- 📱 **phone division** — phones and small ARM boards. Claims above
  ~10 kH/s are not phones.
- 🖥️ **cpu division** — laptops, desktops, servers mining on CPU.
  Claims above ~100 kH/s are not CPU miners.
- 🎮 **gpu division** — discrete GPUs, any hash rate below farm scale.
- 🏭 **farm division** — anything at or above ~500 kH/s, whatever it
  claims. Farms are paid, not feted.

Labels only ever get corrected *up* (a slow desktop stays a desktop;
a "phone" at 50 kH/s does not), unlabeled miners fall back to the
rate-implied family, and the phone-division prize tier is attestation-gated
(§3.6) once prizes exist. Rate bands are fraud bounds, not targets —
generous on purpose, retuned against measured LuckyHash rates
(phone-class CPUs ~0.02–2 kH/s, desktop CPUs ~3–10 kH/s, GTX 1080
~15–21 kH/s; the old 10/60/500 MH/s bands assumed rates ~1000× above
reality and made every real miner a "phone").

Each division has its own seasonal leaderboard (shares + uptime + streaks)
and its own heroes. A phone finishing #3 in the phone division gets celebrated
like a pool finding a block. **Nobody cares they were 4,000th globally.**

Future division prize pools — once prizes exist — come from explicitly-funded
pots (sponsor, treasury, or dev-fund allocations), never from the consensus
prize fund, which is spendable only by Luckynode Draw claims (doc 06 §6.7).

Prizes: bonus share weighting for season placements, badge NFTs/IDs,
fee rebates, merch for season winners. Keep cash prizes modest — status >
money at these sums. **Prize splits are whale-blunted** (sqrt weights +
25% cap once 5+ miners qualify — the same split rule as the jackpot,
doc 06 §6.3): linear pro-rata would let one big rig take almost the
whole pool, which defeats the "phones race phones" point.

## 3.4 Streaks & habits (the retention engine)

- **Uptime streaks**: consecutive-day mining multipliers (pool-side share
  weighting +1%/day up to +30%, resets on 48h gap). Rewards routine.
- **Overnight mode** (mobile): bonus weight for charge-only sessions —
  leans into how phones actually mine.
- **Comeback bonus**: returning after 14+ days idle gets a 7-day boost.
  Churned users are the cheapest users to re-acquire.
- **Heating season events** (northern winter): themed sprints — mining for
  heat is a meme with real energy-economics behind it.

## 3.5 Badges, tipping, social (TRTL's playbook, modernized)

- **Achievement badges** as on-chain IDs/NFTs (free if LuckyID inherited):
  "First share", "30-day streak", "Phone-only month", "Solo block hero",
  season placements. Portable across pools.
- **Faucet + tipping in-wallet**: every wallet ships with one-tap tipping
  and a faucet claim. TRTL proved tipping culture *is* retention.
- **Solo-block hall of fame**: solo miners who find blocks get permanent
  leaderboard + outsized celebration. Keeps solo mining (decentralization)
  aspirational.

## 3.6 Anti-gaming (honest limits — perfect is impossible)

Hard truth: **a server can pretend to be 100 phones.** No protocol fully
prevents division spoofing. Mitigations, layered:

1. **Self-declared devices + statistical policing:** workers declare
   their family (pool) or attest opt-in "self" (app); trailing-rate bars
   and contradicted-claim fallback keep labels honest (§3.6 as shipped).
   No Play Integrity path: miners are banned from the Play Store, so
   the app is sideload-only and no Play verdict can ever arrive.
2. **Statistical policing:** hashrate stability fingerprints, share-timing
   analysis, duplicate-IP clustering flag farm-split accounts for review.
3. **Sub-linear rewards (§3.2):** spoofing gains little by construction.
4. **Human review + community reports** for prize tiers, with public
   disqualification logs (transparency cuts both ways).
5. **Stake-to-enter prize tiers** (tiny, slashable on proof of spoofing):
   optional, Phase 2+.

Accept residual gaming in free tiers; harden only where money is on the line.

## 3.7 What lives where (consensus-minimalism)

| Mechanic | Layer | Consensus change? |
|---|---|---|
| Jackpot blocks + progressive split | Consensus | Yes (the one) |
| Divisions, leaderboards, seasons | Pool + sidecar | No |
| Streaks, comeback bonuses | Pool | No |
| Badges | IDs/NFTs (inherited) or sidecar | No |
| Faucet/tipping | Wallet + treasury | No |
| Attestation-gated division entry | Pool | No |

Rule: a full season of the game must be runnable with **zero hard forks**
after the lottery change ships.
