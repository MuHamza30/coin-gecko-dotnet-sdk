
# Derivatives Tickers List

## Structure

`DerivativesTickersList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Market` | `string` | Optional | derivative market name |
| `Symbol` | `string` | Optional | derivative ticker symbol |
| `IndexId` | `string` | Optional | derivative underlying asset |
| `Price` | `string` | Optional | derivative ticker price |
| `PricePercentageChange24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative ticker price percentage change in 24 hours |
| `ContractType` | `string` | Optional | derivative contract type |
| `Index` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative underlying asset price |
| `Basis` | [`double?`](../../doc/models/precision-enum.md) | Optional | difference of derivative price and index price |
| `Spread` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative bid ask spread |
| `FundingRate` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative funding rate |
| `OpenInterest` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative open interest |
| `Volume24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative volume in 24 hours |
| `LastTradedAt` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivative last updated time |
| `ExpiredAt` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "market": "market4",
  "symbol": "symbol2",
  "index_id": "index_id8",
  "price": "price6",
  "price_percentage_change_24h": 145.4
}
```

