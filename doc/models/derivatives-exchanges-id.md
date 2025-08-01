
# Derivatives Exchanges ID

## Structure

`DerivativesExchangesID`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Optional | derivatives exchange name |
| `OpenInterestBtc` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivatives exchange open interest in BTC |
| `TradeVolume24hBtc` | `string` | Optional | derivatives exchange trade volume in BTC in 24 hours |
| `NumberOfPerpetualPairs` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of perpetual pairs in the derivatives exchange |
| `NumberOfFuturesPairs` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of futures pairs in the derivatives exchange |
| `Image` | `string` | Optional | derivatives exchange image url |
| `YearEstablished` | [`double?`](../../doc/models/precision-enum.md) | Optional | derivatives exchange established year |
| `Country` | `string` | Optional | derivatives exchange incorporated country |
| `Description` | `string` | Optional | derivatives exchange description |
| `Url` | `string` | Optional | derivatives exchange website url |
| `Tickers` | [`List<DerivativesTickersList>`](../../doc/models/derivatives-tickers-list.md) | Optional | - |

## Example (as JSON)

```json
{
  "name": "name8",
  "open_interest_btc": 35.98,
  "trade_volume_24h_btc": "trade_volume_24h_btc2",
  "number_of_perpetual_pairs": 113.24,
  "number_of_futures_pairs": 215.44
}
```

