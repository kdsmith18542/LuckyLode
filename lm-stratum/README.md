# `lm-stratum` — reference pool wire layer

Reference pool: a threaded TCP server speaking Stratum V1 and V2 (Noise
NX) with the Lucky Lode job profile, against a real node or a mock chain
carrying the *real* money rules. No async runtime — std threads only.

- `v1` — protocol types, job registry (16-slot window), pure share
  evaluation (accept/stale/dupe/low-diff/unknown-job/bad-nonce with typed
  reject codes 20–24), JSON-RPC shapes; the worker name is the identity.
- `provider` — `TemplateProvider` seam + `MockProvider`: real LuckyHash
  verification, real `T/100` jackpot trigger, real levy/bonus/cap machine,
  height advance.
- `rpc` — std-only HTTP JSON-RPC client (no async runtime, no HTTP deps).
- `node_provider` — the production provider: `getblocktemplate` → jobs,
  `submitblock` → chain. Verified live 2026-10-11 against the forked node
  (regtest, LuckyHash): two pool-mined shares became blocks 5 and 6.
- `server` — `spawn_server(provider, "127.0.0.1:0")`: per-connection
  threads, per-connection **vardiff** (20 s/share target, 8-share window,
  4×-clamped steps, conn-local jobs at `clean=false`), job broadcast on
  template change, ledger shares, prize-fund credits, jackpot splits,
  block records, counters.
- `client` — blocking client (id-matched responses, buffered notifies).

Wire profile (`mining.notify` params):
`[job_id, header_hex, height, pool_target_hex, net_target_hex, clean]`;
submit: `[worker, job_id, nonce_hex]`. Documented deviations from
public-pool V1: empty extranonce, no `set_difficulty` (targets ride in
notify), no per-share overnight flag yet.

```sh
cargo test -p lm-stratum   # unit + e2e (real TCP on localhost)
```

## Mainnet limits (reference pool, pre-launch)

This is the reference implementation; run it on testnet knowing:

- **Persistence is opt-in.** `--state-file PATH` snapshots the payout
  ledger (owed/paid/fees), worker-name map and block history (capped at
  1000) atomically every 10 s and restores them on boot; delete the file
  to intentionally clear. Since 2026-10-19 the share ledger (raw shares
  + day rollup + comeback state, so streaks/PPLNS survive restarts) and
  last-known worker agents also round-trip the state file. Still
  in-memory only: worker rates and the dedupe ring — after a restart, a
  very recent replay window is forgotten. Without `--state-file` a
  restart loses everything (the ledger's own retention bounds memory,
  not durability).
- **Payouts are v1.** `--payout-threshold/--payout-interval` drive a
  `sendtoaddress` loop from the node wallet (dry-run unless
  `--payout-exec`); worker names double as payout addresses. The loop
  budgets from the wallet's spendable balance (`getbalance`, which
  excludes immature coinbases), so payouts execute on accept while
  immature funds are held and partials are paid as they mature. Not yet
  implemented: fee splits beyond the per-block skim, RBF/priority
  handling. The payout ledger itself now survives restarts with
  `--state-file`; `payout_totals` in `/api/stats` carries the lifetime
  miner-owed coinbase alongside owed/paid/fees, so the conservation
  identity `coinbases == owed + paid + fees` is checkable live
  (`coinbases` = normal value + jackpot bonuses + pot splashes over all
  accepted blocks; prize inflow and seed-fund faucet/dev outputs flow
  through their own ledgers, never the miner one).
- **Auth and TLS are real but minimal.** Stratum takes a shared
  `--pool-password` (or a per-worker token map via `--workers-file`,
  which is authoritative when set; comparisons are constant-time); the
  dashboard's miner API takes a bearer token, never a query string.
  `--tls-cert/--tls-key` serves stratum over TLS and the miner
  (`--tls [--tls-ca PEM]`) verifies. The official public pool serves V1
  over TLS on a second bind (`luckylode.cc:3443`) while the main V1 port
  (`3346`) stays plaintext; the flags are also for operators running
  their own pools. The desktop wallet is plaintext-only (use
  `lm-miner --tls` for 3443). Still bind the dashboard to
  localhost behind a reverse proxy for public deployments.
- **Claims are automatic.** Jackpot / pot / faucet / dev outputs, plus
  the consensus Luckynode Draw claim, are spliced from the node's
  pre-committed per-height advertisements into every template by default
  (draws are fixed by `SHA256D(parent || height)` before grinding), so
  every find lands — the old claim-mode withholding economics no longer
  apply. Prize claims pay the consensus-computed winner's script exactly
  and are recorded outside the miner payout identity. `--no-claim-jackpots
  / --no-claim-pot / --no-claim-faucet / --no-claim-dev / --no-claim-prize`
  opt out; the old `--claim-*` flags are deprecated no-ops. Draw divisors
  are read from the node (`getjackpotinfo`); `--pot-divisor /
  --jackpot-divisor` are regtest-only overrides. The node must run the
  matching build (GBT advertises `jackpotbonus`/`potcredited` and the
  `prizedraw*` advisories). `/api/stats` carries the current-epoch draw
  advisory as `draw` (epoch/budget/remaining/winner; epoch 0 = no
  advisory), rendered as dashboard cards; pool-mined boundary claims land
  in `last_blocks` as `prize_claim`/`prize_winner`.
- **Work-identity dedupe is windowed** (2^16 identities). A replay older
  than the window can pass; accepted as the reference trade-off.
- **Stratum V1 is the default wire; V2 serves alongside it** behind flags
  (pool `--v2-bind [--v2-authority-key HEX | --v2-authority-key-file PATH
  --v2-cert-validity SECS]`, miner `pool --v2 --v2-authority URLKEY|HEX`):
  Noise NX handshake with
  authority pinning, `SetupConnection` negotiation, any number of
  standard channels per encrypted session (per-channel payer/vardiff;
  `CloseChannel` drops one, the connection serves on), `LuckyJob`
  full-template dispatch and `LuckySubmit`
  (u64 nonce) validation through the same registry/dedupe/ledger as V1.
  at most 64 channels per session; V2 auth reuses the V1 password/token
  map (token rides as device id);
  vardiff mirrors V1 per channel (core `SetTarget` + same-header retarget
  jobs; templates reset to the template target). The provider
  seam and money rules carry over. No `set_difficulty` — targets ride in `mining.notify`.
  Wire compatibility is proven by an interop test against `codec_sv2`
  7.0.0 (dev-dependency): a reference handshake against our session,
  both transport directions byte-identical, length tables agreeing.

Shipped: state-file persistence, the payout processor, pool auth
(`--pool-password` / `--workers-file`), V2 multi-channel, a V2-speaking
`lm-miner pool --v2` mode, TLS (`--tls-cert/--tls-key`), the embedded
dashboard/API, and interop against `codec_sv2`'s Encoder/Decoder.
Remaining follow-up: a real device-attestation verifier (the endpoint
accepts self-labels only).
