# DeFi Commands

Query DeFi protocols, investment opportunities, and the user's DeFi positions; execute DeFi transactions (deposit, redeem, LP, claim) with the `baw` CLI. All commands take `--json`.

> **Sign-in required**: every `defi` command needs an active Agentic Wallet session. If the user is not signed in, have them sign in first (`auth signin`).

> **Preview before executing**: before any state-changing command (`deposit`, `redeem`, `lp-add`, `lp-remove`, `claim`), run `defi preview --action <action> ...` with the same parameters, show the user the estimated fee, balance changes, and any warnings, and proceed only after they confirm — unless they explicitly ask to skip confirmation.

Full parameter tables and example responses live in the detail files at the end; this document carries the rules and command shapes needed on every DeFi task.

## Post-trade verification

After a successful state-changing call, backend data is **not** immediately consistent — reads lag behind the change. When the user asks to verify:

1. **On submit, set expectations.** A returned `txHash` means the transaction was **submitted** only — it may still be pending in the mempool and could still fail on-chain (revert, run out of gas, be dropped). Say "submitted; not yet confirmed on-chain. Data may take a moment to update, ask any time to check." Do not claim the deposit / redeem / claim is complete, and do not run a verification query immediately — it will show stale data.
2. **First verification is a normal query**: `defi position` without `--refresh`. Most of the time the data is already updated.
3. **If it still looks stale**, you may call `defi position --refresh` once. Never chain `--refresh` calls: it is **server-side rate-limited**, and refreshes must be spaced **at least several minutes apart**. This is the only exception to the "no `--refresh` by default" rule below.
4. **On a `--refresh` rate-limit error**, do not surface the raw error. Fall back to a regular query, present what is available, and tell the user data may still be syncing and to retry after a few minutes.
5. **Never call a transaction failed from a stale read.** A `txHash` does not prove on-chain success, and a lagging position query does not prove failure. If verification still shows no change, the answer is "syncing — check the block explorer for the tx's on-chain status", not "it failed".

## Display rules (all `defi` commands)

Format the fields below to **exactly 2 decimal places** (round half-up): keep trailing zeros, never use scientific notation, never omit the unit.

| Field kind | Examples in JSON | Render as |
|---|---|---|
| APY / APR (pre-formatted) | `apyDisplay: "4.32%"`, `apyDisplay: "212.00%"` | quote `apyDisplay` verbatim |
| TVL (USD) | `tvl: "1187356864"`, `tvl: "2851031.25"` | `$1,187,356,864.00`, `$2,851,031.25` |
| USD values | `tokenValue`, `protocolTotalValue`, `deFiTotalValue`, `fdv`, `valueUsd` | `$57.40`, `$1,807.99` |
| Health factor | `healthRate: "1.85"` | `1.85` |
| Ratios / shares (0–1) | `ratio: "0.5"` | `50.00%` |
| Slippage (basis points) | `slippageBps: "100"` | `1.00%` |

- **`apyDisplay` is pre-formatted by the backend** (e.g. `"99.63%"`, `"6,800.00%"`). Quote it **verbatim** — never re-compute, re-round, reformat, or drop the thousands separator.
- **`apyBps` is the numeric APY in basis points** (1 bps = 0.01%; 9963 = 99.63%, 680000 = 6,800.00%). Use it **only** for sorting, filtering, and comparisons (e.g. "top 3 by APY"), never for display, and do not multiply, divide, or convert it.
- There is **no raw decimal `apy` field**. For APY reasoning use `apyBps`; to show the user, use `apyDisplay`.
- **APY/APR is base APY only** — it excludes earn campaign / promotional APY, so it may differ from the protocol's official website. Mention this if the user asks why.
- **At protocol level (`defi protocol-list`), APY is the MAX across the protocol's pools / investments**, not what every pool yields. Call it "max APY" or "up to X%"; per-investment APY comes from `defi investment-list --defiProtocolId <id>`.
- `apyType` is `"APY"` (compounded) or `"APR"` (simple); it only labels the rate — the display string is still `apyDisplay`.
- Token amounts (`tokenAmount`) keep their original precision (8+ decimals); do not force them to 2 decimals.
- Numeric IDs (`nftId`, `tickLower`, `tickUpper`, `unlockTime`, chain IDs) are integers; never reformat them.

## Query commands

```bash
baw defi protocol-list [--binanceChainId <id>] [--investType Earn|LiquidityPool] [--sortField apy|tvl] [--sortDirection ASC|DESC] [--page <n>] [--size <n>] --json
baw defi protocol-info --defiProtocolId <defiProtocolId> --json
baw defi investment-list --investType Earn|LiquidityPool [--defiProtocolId <id>] [--contractAddresses <a,b>] [--binanceChainId <id>] [--sortField apy|tvl] [--sortDirection ASC|DESC] [--page <n>] [--size <n>] --json
baw defi investment-info --investmentId <investmentId> --json
baw defi position [--address <address>] [--binanceChainId <id>] [--defiProtocolId <id>] [--refresh] --json
```

Defaults and limits: `protocol-list` sorts by `tvl` `DESC`, page 1, size 200 (max 200); `investment-list` requires `--investType`, sorts by `apy` `DESC`, page 1, size 20 (max 100), and `--contractAddresses` takes at most 2 comma-separated addresses. Chain `56` is BSC. Response shapes are in [defi-query-responses.md](defi-query-responses.md).

- **`investable` (from `investment-info`)**: `true` → all operations allowed. `false` → the product is delisted: refuse new `deposit` / `lp-add`, tell the user it is delisted; only redeem / lp-remove / claim remain.
- **`defi position`** returns the user's positions across supported protocols as Protocol → Pool → PositionCollection → Position → Token; `--address` defaults to the user's wallet. **`--refresh` is never the default** — pass it only when the user explicitly asks to refresh / sync / reload / get the latest on-chain positions, or in step 3 of post-trade verification. It skips cache and is server rate-limited (space refreshes several minutes apart).
- **Reading positions**: always show contract addresses next to token symbols (symbols can be spoofed); group by `protocolName` (one `defiProtocolId` may span several `protocolId`s); warn if any `Lending` collection has `healthRate < 1.5` (high risk) but don't auto-act; `tickLower/tickUpper` are raw ticks — convert to a USD price range only if the user explicitly asks; `positionDetail.active=false` means an LP is out of range; unclaimed rewards/fees are in `tokenList.reward[]`, borrows in `tokenList.borrow[]`. The full hierarchy, field guide, and question-to-layer map are in [defi-position.md](defi-position.md).
- **Derived, not returned**: a redemption is *in progress* when `poolType="Staked"`, `assetType="locked"`, `unlockTime` is set, and `unlockTimeReached=false` (show `unlockTime`); it is *claimable* when `unlockTimeReached=true` — then suggest `defi claim --claimType REDEMPTION ...`. Use the server-computed `unlockTimeReached` directly; don't recompute it. Whether a protocol is supported by Binance Wallet is checked against `defi protocol-list` results **already in the conversation** (the position's `defiProtocolId` in that set → supported); never auto-run `protocol-list` just to check — if it hasn't been run this session and the user asks, suggest they run it.

## Transaction commands

Shared parameters: `--gasLevel LOW|MEDIUM|HIGH` defaults to `MEDIUM`; LP `--slippageBps` defaults to `auto` = 1% (100 bps), otherwise an integer `1`–`4999` (`500` = 5%). Amounts are human-readable units (e.g. `1.5`). Every successful state-changing call returns `{ "success": true, "data": { "txHash": "0x..." } }` — submitted, not confirmed (see post-trade verification). Full parameter tables are in [defi-transactions.md](defi-transactions.md).

```bash
baw defi deposit --investmentId <id> --tokenAddress <address> --amount <amount> [--gasLevel <level>] --json
baw defi redeem --investmentId <id> --tokenAddress <address> [--amount <amount>] [--ratio <ratio>] [--gasLevel <level>] --json
baw defi lp-add --investmentId <id> --tokenAddress <address> --amount <amount> [--nftId <id>] [--priceRange <percent>] [--tickLower <tick>] [--tickUpper <tick>] [--slippageBps <bps>] [--gasLevel <level>] --json
baw defi lp-remove --investmentId <id> --nftId <id> --ratio <ratio> [--slippageBps <bps>] [--gasLevel <level>] --json
baw defi claim --claimType <type> [--investmentId <id>] [--defiProtocolId <id>] [--nftId <id>] [--redemptionId <id>] [--tokenAddress <address>] [--gasLevel <level>] [--binanceChainId <id>] --json
baw defi preview --action DEPOSIT|REDEEM|LP-ADD|LP-REMOVE|CLAIM [action parameters — full list in defi-transactions.md] --json
```

- **`deposit`** (stake/supply): `investmentId` comes from `investment-list`. Refuse when `investable` is `false`.
- **`redeem`** (unstake/withdraw): exactly one of `--amount` or `--ratio` (ratio in `(0, 1]`) must be given. The response may include `redeemDelayDays`: absent/empty → one-shot, funds credit when the tx confirms; present → a lock-up before funds are claimable, where a single or repeated value is a fixed wait (`["7", "7"]` = mature 7 days after submission) and two distinct values are a range (`["7", "15"]` = 7–15 days). With a delay this is two-phase: redeem now, then after maturity the user must explicitly `defi claim --claimType REDEMPTION --redemptionId <id>` to actually receive the funds — tell them so.
- **`lp-add`** (create or top up): you name **one** token but the wallet debits **both** pool tokens — it does **not** swap the input into the paired token, so the user must already hold both in the correct ratio for the range; `--amount` is the named token only, not the combined total. Give exactly one position source: `--nftId` (top up an existing V3/V4 LP NFT), `--priceRange` (new position centered on current price, percent: `5` = ±5%), or `--tickLower`+`--tickUpper` (raw int24, aligned to pool tickSpacing). Refuse when `investable` is `false`.
- **`lp-remove`**: `--ratio` in `(0, 1]`; `"1"` removes the full position.
- **`claim`** (LP fees, rewards, matured redemptions): `--claimType` is `REWARD_PROTOCOL`, `REWARD_INVESTMENT`, `LP_FEE`, or `REDEMPTION`. Required companions: `REWARD_PROTOCOL` → `--defiProtocolId` (`--binanceChainId`, default `56`, applies only in this no-`investmentId` case); `REWARD_INVESTMENT` → `--investmentId`; `LP_FEE` → `--investmentId` + `--nftId`; `REDEMPTION` → `--investmentId` + `--redemptionId`, where the redemption ID is the `positionDetail.positionIndex` from `defi position`. `--tokenAddress` optionally limits the claim to one token.
- **`preview`** (no broadcast): `--action` plus that action's parameters (the preview parameter list in [defi-transactions.md](defi-transactions.md) has no `--redemptionId`). Read the response as: `balanceChange[]` per-token impact with signed `amount` (positive = inflow, negative = outflow) and absolute, non-negative `valueUsd` — render it as before/after balance impact; `feeAndContract.estimatedNetworkFee` is the gas estimate in the chain's native token (e.g. BNB); `feeAndContract.interactWith.address` is the contract the tx will call — show it for transparency; `warnings[]` are non-blocking (e.g. health factor) and **all** must be surfaced before the user confirms.

## Detail Files

- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-query-responses.md` — full parameter tables and example responses for `protocol-list`, `protocol-info`, `investment-list`, and `investment-info`; open with `muse.read` when parsing a query response or checking a query parameter.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-position.md` — `defi position` hierarchy, field reference, question-to-layer map, derived insights, and an example response; open with `muse.read` when interpreting position output beyond the summary above.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-transactions.md` — full parameter tables, response shapes, the two-phase redemption flow, and preview field notes for `deposit`, `redeem`, `lp-add`, `lp-remove`, `claim`, and `preview`; open with `muse.read` before building a transaction or preview call whose parameters aren't settled by the summary above.
