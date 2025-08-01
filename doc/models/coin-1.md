
# Coin 1

## Structure

`Coin1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | coin ID |
| `CoinId` | [`double?`](../../doc/models/precision-enum.md) | Optional | - |
| `Name` | `string` | Optional | coin name |
| `Symbol` | `string` | Optional | coin symbol |
| `MarketCapRank` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin market cap rank |
| `Thumb` | `string` | Optional | coin thumb image url |
| `Small` | `string` | Optional | coin small image url |
| `Large` | `string` | Optional | coin large image url |
| `Slug` | `string` | Optional | coin web slug |
| `PriceBtc` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin price in btc |
| `Score` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin sequence in the list |
| `Data` | [`Data`](../../doc/models/data.md) | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "coin_id": 226.78,
  "name": "name2",
  "symbol": "symbol4",
  "market_cap_rank": 163.22
}
```

