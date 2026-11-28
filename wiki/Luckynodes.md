# Luckynodes

Luckynodes are the stakers' route into the game layer. A Luckynode is
an **on-chain identity in the `ln-` namespace** (a LuckyID name) whose
primary address receives draw winnings. There is no bond, no escrow and
no pool registry — eligibility is consensus state.

## Run one

1. Register an `ln-` identity on chain with the payout address you want
   (the wallet's **Luckynodes** tab does this; or `luckynode
   --register-only`). Registration costs the chain's identity fee
   (100 tLKYL on the current testnet).
2. Keep it live: the identity must be updated (a heartbeat transaction)
   within the liveness window — once per epoch is plenty. The wallet's
   Luckynodes tab or the standalone `luckynode` daemon submits
   heartbeats automatically while running.
3. Watch yourself on the wallet Luckynodes tab or the explorer rewards
   page.

## The Draw

Each epoch the chain picks a winner from live `ln-` identities
(tenure-weighted, not stake-weighted). Any block in the epoch can carry
the claim: the first builder to attach it pays the winner straight from
the **Prize Fund** — never the builder.

- Epoch length: **3 blocks on testnet** (2,880 on mainnet).
- Budget: `min(10% of trailing-epoch inflow + 2% of the fund balance +
  1 LKYL, fund balance)` (rev 1.4). On testnet's 3-block epochs that is
  ~17 tLKYL per epoch against a ~790 tLKYL fund, so the testnet fund
  drains over tens of epochs by design; mainnet's 2,880-block epoch is
  the intended economics.
- The 2% balance term activates at **h1,200** (epoch 400); earlier epochs
  use the legacy 10%-of-inflow budget. Upgrade nodes before h1,200 — the
  budget is consensus-validated.
- The ticket is fixed before the epoch starts (a hash of the previous
  epoch's start block), so nothing can be withheld or ground.

The old pool-run registry, bonds and cosigns are retired. Pools are
pure hashrate aggregation now.
