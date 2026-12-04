# Changelog

All notable changes to the Lucky Lode reference software. The project is
pre-1.0; minor versions may change APIs.

## Unreleased — rev 1.4 (2026-11-28)

- Prize Draw budget is balance-aware:
  `min(10% trailing-epoch inflow + 2% of fund balance + 1 LKYL, fund
  balance)`. Active at mainnet/regtest genesis and testnet h1,200
  (epoch 400); earlier epochs replay the legacy inflow-only formula.
- The node and the Rust mirror `lm-rewards::prize` are KAT-pinned with
  the new vectors.
- v0.2.1 is the release vehicle. Both nodes must run the rev 1.4 build
  before testnet h1,200 — the budget is consensus-validated.
- The Luckynode Draw is stake-weighted: an entrant's weight is the
  coinstake value paid to the identity's primary address over the
  trailing epoch, times the tenure tier (1× / 1.5× / 2×), with a 1 LKYL
  floor; identities that did not stake are not entrants. Activates with
  the rev 1.4 budget (mainnet/regtest genesis, testnet h1,200). The Rust
  mirror is `lm-rewards::prize::stake_weight`, pinned to the node's KAT
  vectors.
- Draw entrants are enumerated from the trailing epoch of the branch under
  validation (not the cross-branch address index), capped at 10,000, and
  the scan fails closed if a block cannot be read.

### Security and hardening (2026-11-28 audit)

- Pool/stratum: V2 sessions get V1's pre-auth and idle deadlines and a
  256 KiB inbound frame cap; V1 line reads are bounded; the worker-stats
  map is capped; `/api/stats` no longer holds the cache lock across node
  RPCs; the dashboard sends CSP and `nosniff`.
- Faucet: reservations are made under the limits lock and rolled back if
  the send fails; adds a global daily cap and a wallet-balance floor.
- Explorer: 128-connection cap, header deadline, poison-tolerant index
  lock, 4 MiB feed cap.
- Miner: the thermal pause latch survives a sensor dropout.
- Wallet: reveal obeys the idle lock; the vault writes atomically with
  fsync + rename; RPC/pool response bodies cap at 8 MiB; luckynode
  registration and heartbeats refuse non-loopback nodes; managed nodes
  read RPC credentials from a 0600 `-conf` file instead of argv; the
  Miner tab has a TLS toggle for the official pool's `:3443` bind.
- Android 0.3.2: fresh installs default to Stratum V2
  (Noise) with the official authority pin; a blank or invalid pin now
  refuses to connect instead of connecting unpinned. The new
  `android-release` workflow builds both ABIs and signs the APK on the
  runner from repository secrets.
- `faucet`, `monitor`, `explorer`, `luckynode` and `lm-sync` accept
  `--rpc-pass-file` or an environment variable (flag > file > env), so the
  RPC password no longer appears in `/proc/<pid>/cmdline`.
- CI runs `cargo audit` on the workspace and wallet lockfiles; vulnerable
  transitive dependencies (`rustls-webpki`, `cookie`, `url`) were bumped.
  The `libsqlite3-sys` advisory is accepted for the explorer, which only
  opens its own database.

## v0.2.0 — 2026-11-27

Hardening release: bounded pool state, safer faucet/state handling,
chain-wide draw claims in the explorer, draw-assembly QA coverage, a
standalone KAT gate that runs without a depends tree, green CI on both
architectures, and the first Stratum V2 authority-key file support.

### Added

- Explorer: paginated block index (`/blocks`, `/api/blocks`), block
  prev/next navigation, search on every detail page, address history
  paging, Prize Fund + current Luckynode Draw on the rewards page,
  outage/staleness banners, per-page titles, SVG favicon, node-derived
  ticker.
- Pool dashboard: current-epoch draw card, open-pool "My miner" lookup,
  URL-hash tabs, connecting/stale states, mobile table scrolling.
- Wallet: lock-screen recovery from the backup phrase, first-run
  create/restore tabs, two-step review for registration and key import,
  persistent Miner settings, tab-independent notifications, shared
  number formatters, accessibility labels/focus/keyboard rows, loading
  states.
- `--version` on every binary; per-binary CLI contract tests.
- Contributor setup for node, wallet, Android and a local regtest stack;
  pool/explorer API reference (`guides/api.md`); READMEs for every crate.
- Node: a draw-assembly regtest suite (`qa/draw_assembly_test.sh`) covering
  entrant enumeration, liveness/tenure, claims, credit-once, reorg
  conservation, revocation and the winner-script collision rule; the
  weekly node CI build runs it.
- Pool: `--v2-authority-key-file` keeps the V2 authority secret in a
  0600 file instead of the command line/unit file.

### Changed

- Pool: `--mock` is now required for the mock chain; startup prints
  chain/auth/state; SIGINT saves state like SIGTERM; fee percentages
  above 100% are rejected.
- Faucet and the luckynode daemon refuse non-testnet chains without
  `--allow-mainnet`; their state files fail closed when corrupt.
- Luckynode daemon state writes are atomic; duplicate heartbeats on an
  idle chain are suppressed.
- `lm-sync` rejects unknown flags/non-numeric values and refuses
  equal-height divergent pulls.
- Explorer supply/node views are cached off the index lock; the emission
  schedule and base-unit formatting live once in `lm-rewards`.
- CPU-only miner builds (`--no-default-features`) work again; CI covers
  the wallet and mobile facade.
- CI: wallet job (tests + clippy + frontend build), CPU-only and
  `lm-mobile` checks.
- Pool: state files are version-checked on load, dust balances are held
  below 0.001 when no threshold is configured, and conflicting
  pot/jackpot divisor flags refuse to start instead of serving templates
  the node rejects.
- Miner: eight consecutive rejects on one endpoint rotate to the next
  fallback pool.
- Explorer: solo/staker draw claims are indexed from the chain, reorgs
  drop the height's game row, and header details backfill from the sync
  loop (this fork's nonce is a 64-char hex string).
- Wallet solo mining re-reads HD cursors on every template fetch.
- Android 0.3.1 carries the rotated V2 authority pin.
- Node: `-prune` is refused on LuckyHash chains (pruned nodes cannot
  validate draw claims); the identity/address index carries a persisted
  format version and fails closed on a mismatch.

### Fixed

- Pool dashboard: stored XSS via worker names/agents (escaping was a
  no-op), duplicate payouts table, footer markup, payout badge.
- Explorer: quote-safe escaping, real 404 statuses/JSON errors, search
  redirects, negative amounts losing their sign, mainnet ticker
  mislabelling.
- Wallet: pot tier shown as a percent (87 vs the 25% band), previews
  editable after review, lock-screen dead end, own-send change
  announced as a payout.
- Consensus docs: testnet RPC port, draw seed/claim epoch math,
  `<=` target comparison, four-seed fair-launch wording.
- Mutex poisoning could cascade through pool/wallet threads (206 lock
  sites now recover instead of panicking).
- Faucet: state-changing GET removed (POST-only), exact sat amounts, the
  per-IP window trusts only the proxy-appended address, and the listener
  is connection-capped.
- Node: the PBaaS block cache is keyed by claim-awareness, so GBT and
  the internal miner no longer share a template that silently forfeited
  or leaked claims; zero-value claim legs are not emitted; the `lucky`
  CLI carries the Lucky Lode emission schedules (no more empty-era
  segfault).

### Removed

- Dead bond-era pool helpers and coinbase-script derivation.
- Stale bond/cosign/league language across docs, wiki and crate READMEs.

## v0.1.0 — initial testnet software

First tagged snapshot of the reference stack: LuckyHash PoW, LWMA
difficulty, jackpot/Lucky Pot/prize-fund rules, Stratum V1+V2 pool,
CPU/OpenCL miner, desktop wallet, explorer, faucet, monitors and the
Android miner (0.2.0 APK).
