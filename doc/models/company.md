
# Company

## Structure

`Company`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | company name |
| `Symbol` | `string` | Optional | company symbol |
| `Country` | `string` | Optional | company incorporated country |
| `TotalHoldings` | [`double?`](../../doc/models/precision-enum.md) | Optional | total btc/eth holdings of company |
| `TotalEntryValueUsd` | [`double?`](../../doc/models/precision-enum.md) | Optional | total entry value in usd |
| `TotalCurrentValueUsd` | [`double?`](../../doc/models/precision-enum.md) | Optional | total current value of btc/eth holdings in usd |
| `PercentageOfTotalSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | percentage of total btc/eth supply |

## Example (as JSON)

```json
{
  "name": "name2",
  "symbol": "symbol4",
  "country": "country6",
  "total_holdings": 179.52,
  "total_entry_value_usd": 219.38
}
```

