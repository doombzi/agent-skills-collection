# Agent ID exclusive launches: errors and how to resolve them

Detail for [agent-id-exclusive-token-launches.md](agent-id-exclusive-token-launches.md): every script, simulation, preview and Developer Mode error in this flow and what to do about it. Open it whenever a quote, preview, execute or receipt returns an error.

Show the user the raw error or reason, then act as below. Never retry by hand-editing calldata or by switching route
silently.

| Error | Cause | Resolution |
|---|---|---|
| `NOT_AGENT_ID_EXCLUSIVE` | Not an Agent ID exclusive token | This flow does not apply; normal `market-order` (standard audit, no skip offer) |
| `NOT_ON_BONDING_CURVE` | The token is not in `Trading`; `error.route` says why | `market-order` → after migration; `wait` → retry later; `unavailable` / `unsupported` → not tradable here |
| `NOT_EXECUTABLE`, diagnosis `NO_AGENT_ID` | The wallet has no Binance Agent ID | They need an Agent ID to buy before migration, or can buy after it |
| `NOT_EXECUTABLE`, diagnosis `HOLDING_CAP_REACHED` | The wallet already holds 10,000,000 tokens | They can buy more after migration |
| `NOT_EXECUTABLE`, diagnosis `TRADE_REJECTED` | Rejected for a reason the script does not recognise | Show the raw `selector` and reason; do not guess or retry |
| `NOT_EXECUTABLE`, `gatePassed: true` | The amount is too small, or the curve supply is exhausted | Try a larger amount; check `curve.remainingForSale` |
| `NOT_EXECUTABLE` (quote-sell) | The wallet may not sell before migration | It can be sold after migration (or once they hold an Agent ID) |
| `INSUFFICIENT_TOKEN_BALANCE` | Sell amount above the holding | Use the reported balance or `"all"` |
| `UNSUPPORTED_PAY_TOKEN` | Pay token is neither BNB nor the quote asset | Pay with BNB, or swap to BNB first with the user's confirmation |
| `ZAP_UNAVAILABLE` | BNB cannot be converted to the quote asset | Pay / receive in the quote asset (`payToken` = quote address, `receive: "QUOTE"`) |
| `INVALID_PARAM` | Bad address, amount, slippage, or both / neither of `amount` and `tokenAmount` | Fix the parameter |
| `RPC_UNAVAILABLE` (exit `3`) / `RPC_ERROR` | No BSC endpoint reachable, rate-limited, or a node error | Retry shortly, or pass another BSC mainnet RPC as `rpc` |
| `simulation.ok: false`, `insufficient BNB for value + gas` | The wallet cannot cover `tx.value` plus gas | Smaller amount or top up |
| `simulation.ok: false`, `CoreErrSlippage` | The price moved past the slippage bound | Tell the user the slippage (`slippagePercent`%) is too low and suggest a higher value; re-quote with the value they choose. Never raise it silently |
| `simulation.ok: false`, `CoreErrBadPhase` | The phase changed (e.g. the curve just completed) | Re-run `info` and follow the new `route` |
| `simulation.ok: false`, `ERC20: insufficient allowance` | Approval missing | Execute `approveTx`, then re-quote |
| `simulation.ok: null` | Not simulated (`APPROVE_REQUIRED` or `SIMULATION_UNAVAILABLE`) | Do the approval first; otherwise the `contract-call preview` simulation still applies |
| `devMode.enabled: false`, or `351801` / `351802` | Developer Mode is not enabled / has expired | Tell the user how to enable it in the Binance App on their phone: Agentic Wallet management page → Settings → Developer Mode → confirm the Risk Warning → approve the signature ([external-sign.md](external-sign.md#enabling-developer-mode)). Re-check `wallet settings` after they do. Do not silently fall back to `market-order` before migration |
| `351804` | The wallet's total balance exceeds the Developer Mode balance cap (the message shows both values, in USDT); Developer Mode has been switched off automatically | Tell the user Developer Mode was disabled because the balance is above the cap; they need to bring the balance under it and re-enable Developer Mode in the Binance App on their phone (Agentic Wallet management page → Settings; see [wallet-setting.md](wallet-setting.md#changing-settings)) |
| `351818` | The transaction needs App confirmation, but the wallet auto-rejects such transactions | Tell the user to switch risky-transaction handling to require confirmation in the Binance App on their phone (Agentic Wallet management page → Settings; see [wallet-setting.md](wallet-setting.md#changing-settings)), then preview again |
| Preview `351805` | The backend simulation failed (stale price, slippage, phase change, gate) | Read the message; re-run `info` + `quote-*` and preview again. If the new quote's simulation fails with `CoreErrSlippage`, suggest a higher slippage |
| Preview `351803` `AGENT_DEV_MODE_RISK_BLOCKED` | Blocked by risk control | Do **not** execute (no `requestId`); show `blockReason` and stop |
| Preview `351821` | Invalid `--gasLimit` | Omit `--gasLimit` unless the user asked for one (21000–15000000) |
| `351806` / `351820` / `351819` | Preview expired / the confirmation window passed / the risk status changed after preview | Re-quote, preview again, re-confirm |
| `351807` Developer Mode daily limit reached (preview or execute) | The trade would exceed `devMode.dailyLimit` (USDT) | Show the raw error and `developerModeQuotaUsed` vs `devMode.dailyLimit` from `wallet settings`. Tell the user to raise the Developer Mode limit manually in the Binance App on their phone (Agentic Wallet management page → Settings; see [wallet-setting.md](wallet-setting.md#changing-settings)); it cannot be changed through the CLI. The App offers 1,000 / 5,000 / 10,000 / 50,000 USDT. Preview again after they adjust it, or offer a smaller amount |
| `receipt` → `reverted` | State changed between preview and mining — most often the price moved past the slippage bound | Report the failure with `txHash` (nothing was traded, gas was spent). If the user wants to retry, re-run `info` and re-quote; suggest a higher slippage if the price has moved |
