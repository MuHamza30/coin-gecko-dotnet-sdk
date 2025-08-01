
# Derivatives Exchanges

## Structure

`DerivativesExchanges`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | derivatives exchange name |
| `Id` | `string` | Optional | derivatives exchange ID |
| `OpenInterestBtc` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivatives exchange open interest in BTC |
| `TradeVolume24hBtc` | `string` | Optional | derivatives exchange trade volume in BTC in 24 hours |
| `NumberOfPerpetualPairs` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of perpetual pairs in the derivatives exchange |
| `NumberOfFuturesPairs` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of futures pairs in the derivatives exchange |
| `Image` | `string` | Optional | derivatives exchange image url |
| `YearEstablished` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivatives exchange established year |
| `Country` | `string` | Optional | derivatives exchange incorporated country |
| `Description` | `string` | Optional | derivatives exchange description |
| `Url` | `string` | Optional | derivatives exchange website url |

## Example (as JSON)

```json
{
  "name": "name6",
  "id": "id6",
  "open_interest_btc": 122.6,
  "trade_volume_24h_btc": "trade_volume_24h_btc0",
  "number_of_perpetual_pairs": 26.62
}
```

