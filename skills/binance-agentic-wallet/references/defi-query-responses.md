# DeFi Query Commands — Parameters and Responses

Detail for `defi protocol-list`, `defi protocol-info`, `defi investment-list`, and `defi investment-info`. The sign-in gate and display rules in [defi.md](defi.md) apply to all of these.

## `defi protocol-list`

List DeFi protocols with TVL and APY metrics. Its APY is the **max** APY across the protocol's pools — present it as "max APY" / "up to X%" (see [defi.md](defi.md)).

```bash
baw defi protocol-list [--binanceChainId <binanceChainId>] [--investType <investType>] [--sortField <sortField>] [--sortDirection <sortDirection>] [--page <page>] [--size <size>] --json
# Example: BSC Earn protocols
baw defi protocol-list --binanceChainId 56 --investType Earn --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--binanceChainId` | No | — | Filter by chain ID (e.g. `56` for BSC) |
| `--investType` | No | — | `Earn` or `LiquidityPool` |
| `--sortField` | No | `tvl` | Sort by `apy` or `tvl` |
| `--sortDirection` | No | `DESC` | `ASC` or `DESC` |
| `--page` | No | `1` | Page number |
| `--size` | No | `200` | Results per page (max `200`) |

Response:

```json
{
  "success": true,
  "data": {
    "total": 2,
    "list": [
      {
        "defiProtocolId": "protocol_abc",
        "protocolName": "Protocol ABC",
        "description": "...",
        "protocolLogo": "https://...",
        "tvl": "1187356864",
        "apyBps": 2900,
        "apyDisplay": "29.00%",
        "investType": ["Earn"],
        "supportedChains": ["56"]
      }
    ]
  }
}
```

## `defi protocol-info`

Detailed information about a specific DeFi protocol.

```bash
baw defi protocol-info --defiProtocolId <defiProtocolId> --json
baw defi protocol-info --defiProtocolId protocol_abc --json
```

`--defiProtocolId` is required (e.g. `protocol_abc`).

Response:

```json
{
  "success": true,
  "data": {
    "defiProtocolId": "protocol_abc",
    "protocolName": "Protocol ABC",
    "protocolLogo": "https://...",
    "description": "...",
    "websiteUrl": "https://...",
    "investType": ["Earn"],
    "supportedChains": ["56"],
    "tvl": "1187356864",
    "tags": ["DeFi", "Lending"],
    "founded": "2020",
    "fdv": "83304822.86",
    "totalFunding": null,
    "socialLinks": { "x": "...", "discord": null, "github": null, "linkedin": null },
    "team": [ { "name": "...", "role": "...", "twitter": "...", "linkedin": "...", "bio": "..." } ],
    "fundRaising": [ { "round": "Seed", "amount": "...", "date": "...", "investors": ["..."] } ],
    "securityScore": "85",
    "dimensionScores": { "codeSecurity": "...", "fundamentalHealth": "..." },
    "highlights": ["..."],
    "faq": [ { "title": "...", "answer": "..." } ]
  }
}
```

## `defi investment-list`

List DeFi investment opportunities. `--investType` is required.

```bash
baw defi investment-list --investType <investType> [--defiProtocolId <defiProtocolId>] [--contractAddresses <addresses>] [--binanceChainId <binanceChainId>] [--sortField <sortField>] [--sortDirection <sortDirection>] [--page <page>] [--size <size>] --json
baw defi investment-list --investType Earn --defiProtocolId protocol_abc --json
```

| Parameter | Required | Default | Description |
|---|---|---|---|
| `--investType` | Yes | — | `Earn` or `LiquidityPool` |
| `--defiProtocolId` | No | — | Filter by protocol ID |
| `--contractAddresses` | No | — | Filter by token contract addresses (comma-separated, max 2) |
| `--binanceChainId` | No | — | Filter by chain ID |
| `--sortField` | No | `apy` | Sort by `apy` or `tvl` |
| `--sortDirection` | No | `DESC` | `ASC` or `DESC` |
| `--page` | No | `1` | Page number |
| `--size` | No | `20` | Results per page (max `100`) |

Response:

```json
{
  "success": true,
  "data": {
    "total": 21,
    "list": [
      {
        "binanceChainId": "56",
        "defiProtocolId": "protocol_abc",
        "protocolName": "Protocol ABC",
        "investmentId": "0e82...",
        "investmentName": "TOKEN_A",
        "investType": "Earn",
        "apyType": "APY",
        "apyBps": 400,
        "apyDisplay": "4.00%",
        "tvl": "2851031.25"
      }
    ]
  }
}
```

## `defi investment-info`

Full details for a single investment.

```bash
baw defi investment-info --investmentId <investmentId> --json
baw defi investment-info --investmentId 0e82... --json
```

`--investmentId` is required.

Response:

```json
{
  "success": true,
  "data": {
    "binanceChainId": "56",
    "defiProtocolId": "protocol_abc",
    "protocolName": "Protocol ABC",
    "protocolLogo": "https://...",
    "investmentId": "...",
    "investmentName": "TOKEN_A",
    "investType": "Earn",
    "investable": true,
    "apyBps": 400,
    "apyDisplay": "4.00%",
    "apyType": "APY",
    "tvl": "2851031.25",
    "poolAddress": null,
    "feeRate": null,
    "assetTokenList": [ { "tokenAddress": "0x4bd1...", "tokenName": "Token A", "tokenSymbol": "TKA" } ],
    "rewardTokenList": [ { "tokenAddress": "0x...", "tokenName": "...", "tokenSymbol": "RWD" } ],
    "lpTokenList": null,
    "borrowTokenList": null
  }
}
```

Field notes:

- `investable`: `true` → all operations allowed. `false` → product is delisted; refuse new `deposit` / `lp-add` requests and tell the user the product is delisted; only redeem / lp-remove / claim remain available.

## Detail Files

- `~/workspace/custom-skills/binance-agentic-wallet/references/defi.md` — gates, post-trade verification, display rules, and command summaries; open with `muse.read` at the start of any DeFi task.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-position.md` — `defi position` hierarchy, field reference, and derived insights; open with `muse.read` when interpreting position output.
- `~/workspace/custom-skills/binance-agentic-wallet/references/defi-transactions.md` — transaction and preview parameters; open with `muse.read` before building a deposit, redeem, LP, claim, or preview call.
