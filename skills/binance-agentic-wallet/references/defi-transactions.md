# DeFi Transactions — Parameters and Responses

Detail for `defi deposit`, `defi redeem`, `defi lp-add`, `defi lp-remove`, `defi claim`, and `defi preview`. The sign-in gate, preview-before-executing rule, post-trade verification flow, and display rules in [defi.md](defi.md) apply to all of these.

Shared parameters, stated once here instead of in each table below: every command below takes `--gasLevel LOW|MEDIUM|HIGH`, default `MEDIUM`; the LP commands take `--slippageBps`, default `auto` = 1% (100 bps), otherwise an integer `1`–`4999` (e.g. `500` = 5%).

Unless noted, a successful state-changing call returns only a submitted transaction hash:

```json
{ "success": true, "data": { "txHash": "0xabc123..." } }
```

A `txHash` means submitted, not confirmed — see post-trade verification in [defi.md](defi.md).

## `defi deposit`

Deposit / stake / supply assets to a DeFi protocol. Refuse if the investment's `investable` is `false` (delisted).

```bash
baw defi deposit --investmentId <investmentId> --tokenAddress <tokenAddress> --amount <amount> [--gasLevel <gasLevel>] --json
baw defi deposit --investmentId 0e82... --tokenAddress 0x55d398326f99059fF775485246999027B3197955 --amount 1.5 --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--investmentId` | Yes | — | Investment product ID (from `investment-list`) |
| `--tokenAddress` | Yes | — | Token contract address to deposit |
| `--amount` | Yes | — | Amount in human-readable units (e.g. `1.5`) |

## `defi redeem`

Redeem / unstake / withdraw assets from a DeFi protocol.

```bash
baw defi redeem --investmentId <investmentId> --tokenAddress <tokenAddress> [--amount <amount>] [--ratio <ratio>] [--gasLevel <gasLevel>] --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--investmentId` | Yes | — | Investment product ID |
| `--tokenAddress` | Yes | — | Token contract address to redeem |
| `--amount` | No* | — | Human-readable units (e.g. `1.5`); mutually exclusive with `--ratio` |
| `--ratio` | No* | — | Ratio `(0, 1]`; mutually exclusive with `--amount` |

\* Either `--amount` or `--ratio` must be provided.

Response adds an optional delay field:

```json
{ "success": true, "data": { "txHash": "0xabc123...", "redeemDelayDays": ["7", "15"] } }
```

`redeemDelayDays` (optional `List<String>`): empty/absent → one-shot redeem, funds credit as soon as the tx confirms. Present and non-empty → the protocol requires a lock-up before funds are claimable. A single value or repeated values mean a fixed wait (e.g. `["7", "7"]` = funds mature 7 days after the redeem is submitted); two distinct values are a range (e.g. `["7", "15"]` = mature somewhere between 7 and 15 days after submission). Tell the user funds will be claimable after that delay, and that they must call `defi claim --claimType REDEMPTION --redemptionId <id> ...` later to actually withdraw.

### Two-phase redemption flow

For protocols with non-empty `redeemDelayDays` (e.g. a 7-day unstake):

1. **Phase 1 — submit redeem**: `defi redeem ...` returns `txHash` and `redeemDelayDays`; the position enters redemption-in-progress (derived in [defi-position.md](defi-position.md)).
2. **Phase 2 — claim matured redemption**: after the delay, the position becomes claimable; the user must explicitly call `defi claim --claimType REDEMPTION --redemptionId <id> ...` to receive the unstaked funds.

No delay → single-step redeem, no Phase 2.

## `defi lp-add`

Add liquidity to an LP position (create new or top up existing). Refuse if the investment's `investable` is `false` (delisted).

> **You name one token; the wallet debits BOTH.** An LP position requires both pool tokens, but `lp-add` takes only **one** `--tokenAddress` + `--amount`. The wallet does **not** swap the input into the paired token; the user must already hold both tokens in the correct ratio for the chosen price range.

```bash
baw defi lp-add --investmentId <investmentId> --tokenAddress <tokenAddress> --amount <amount> [--nftId <nftId>] [--priceRange <percent>] [--tickLower <tickLower>] [--tickUpper <tickUpper>] [--slippageBps <slippageBps>] [--gasLevel <gasLevel>] --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--investmentId` | Yes | — | LP investment product ID |
| `--tokenAddress` | Yes | — | Token contract address |
| `--amount` | Yes | — | Human-readable units (e.g. `1.5`); the specified token only, not the combined total |
| `--nftId` | No* | — | Position source: top up existing V3/V4 LP NFT tokenId |
| `--priceRange` | No* | — | Position source: new position centered on current pool price; percent, e.g. `5` = ±5% |
| `--tickLower` | No* | — | Position source: new position lower tick (raw int24, aligned to pool tickSpacing) |
| `--tickUpper` | No* | — | Position source: new position upper tick (raw int24, aligned to pool tickSpacing) |

\* Provide exactly one position source: `--nftId`, `--priceRange`, or `--tickLower`+`--tickUpper`.

## `defi lp-remove`

Remove liquidity from an LP position.

```bash
baw defi lp-remove --investmentId <investmentId> --nftId <nftId> --ratio <ratio> [--slippageBps <slippageBps>] [--gasLevel <gasLevel>] --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--investmentId` | Yes | — | LP investment product ID |
| `--nftId` | Yes | — | LP NFT tokenId |
| `--ratio` | Yes | — | Removal ratio `(0, 1]`; `"1"` removes the full position |

## `defi claim`

Claim LP fees, protocol/investment rewards, or matured redemptions.

```bash
baw defi claim --claimType <claimType> [--investmentId <investmentId>] [--defiProtocolId <defiProtocolId>] [--nftId <nftId>] [--redemptionId <redemptionId>] [--tokenAddress <tokenAddress>] [--gasLevel <gasLevel>] [--binanceChainId <binanceChainId>] --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--claimType` | Yes | — | `REWARD_PROTOCOL` / `REWARD_INVESTMENT` / `LP_FEE` / `REDEMPTION` |
| `--investmentId` | No* | — | Required for `REWARD_INVESTMENT`, `LP_FEE`, and `REDEMPTION` |
| `--defiProtocolId` | No* | — | Required for `REWARD_PROTOCOL` |
| `--nftId` | No* | — | LP NFT tokenId; required for `LP_FEE` |
| `--redemptionId` | No* | — | Required for `REDEMPTION`; this is the `positionDetail.positionIndex` returned by `defi position` |
| `--tokenAddress` | No | — | Limit the claim to a specific token |
| `--binanceChainId` | No | `56` | Chain ID; only needed when `--investmentId` is absent (i.e. `REWARD_PROTOCOL`) |

\* Required parameters depend on `--claimType`.

## `defi preview`

Preview a DeFi transaction without broadcasting. Returns estimated gas, balance changes, and warnings. Run it before every state-changing command (see [defi.md](defi.md)).

```bash
baw defi preview --action <action> [--investmentId <investmentId>] [--tokenAddress <tokenAddress>] [--amount <amount>] [--ratio <ratio>] [--nftId <nftId>] [--priceRange <percent>] [--tickLower <tickLower>] [--tickUpper <tickUpper>] [--slippageBps <slippageBps>] [--claimType <claimType>] [--defiProtocolId <defiProtocolId>] [--gasLevel <gasLevel>] [--binanceChainId <binanceChainId>] --json
baw defi preview --action DEPOSIT --investmentId 0e82... --tokenAddress 0x55d3... --amount 1.5 --json
```

`--action` is required: `DEPOSIT` / `REDEEM` / `LP-ADD` / `LP-REMOVE` / `CLAIM`. The other parameters are the corresponding action command's, within the list in the syntax above — note it has no `--redemptionId`.

Response:

```json
{
  "success": true,
  "data": {
    "balanceChange": [
      { "tokenSymbol": "USDT",  "tokenAddress": "0x55d398...", "amount": "-1.5", "valueUsd": "1.50" },
      { "tokenSymbol": "vUSDT", "tokenAddress": "0xfd5840...", "amount": "1.5",  "valueUsd": "1.50" }
    ],
    "feeAndContract": {
      "estimatedNetworkFee": { "amount": "0.00012", "tokenSymbol": "BNB", "valueUsd": "0.07" },
      "interactWith":        { "address": "0xfD36..." }
    },
    "warnings": []
  }
}
```

Field notes:

- `balanceChange[]`: per-token expected balance changes. `amount` is signed — **positive = inflow** to the user, **negative = outflow**. `valueUsd` is the **absolute** USD value (always non-negative). Render as before/after balance impact.
- `feeAndContract.estimatedNetworkFee`: estimated network gas; `amount` is in the chain's native gas token (`tokenSymbol`, e.g. BNB).
- `feeAndContract.interactWith.address`: smart contract the main tx will call. Show it for transparency.
- `warnings[]`: non-blocking pre-flight warnings (e.g. health factor). **Surface all warnings to the user before they confirm.**

## Detail Files

- `~/workspace/custom-skills/binance-agentic-wallet/references/defi.md` — gates, post-trade verification, display rules, and command summaries; open with `muse.read` at the start of any DeFi task.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-query-responses.md` — protocol/investment query parameters and responses; open with `muse.read` when parsing those responses.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-position.md` — `defi position` hierarchy, field reference, and derived insights; open with `muse.read` when interpreting position output.
