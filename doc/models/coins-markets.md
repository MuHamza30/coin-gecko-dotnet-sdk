
# Coins Markets

## Structure

`CoinsMarkets`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | coin ID |
| `Symbol` | `string` | Optional | coin symbol |
| `Name` | `string` | Optional | coin name |
| `Image` | `string` | Optional | coin image url |
| `CurrentPrice` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin current price in currency |
| `MarketCap` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin market cap in currency |
| `MarketCapRank` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `FullyDilutedValuation` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin fully diluted valuation (fdv) in currency |
| `TotalVolume` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin total trading volume in currency |
| `High24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr price high in currency |
| `Low24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr price low in currency |
| `PriceChange24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency |
| `PriceChangePercentage24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage |
| `MarketCapChange24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency |
| `MarketCapChangePercentage24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage |
| `CirculatingSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin circulating supply |
| `TotalSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin total supply |
| `MaxSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin max supply |
| `Ath` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) in currency |
| `AthChangePercentage` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin all time high (ATH) change in percentage |
| `AthDate` | `DateTime?` | Optional | coin all time high (ATH) date |
| `Atl` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) in currency |
| `AtlChangePercentage` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin all time low (atl) change in percentage |
| `AtlDate` | `DateTime?` | Optional | coin all time low (atl) date |
| `Roi` | `string` | Optional | - |
| `LastUpdated` | `DateTime?` | Optional | coin last updated timestamp |

## Example (as JSON)

```json
{
  "id": "id4",
  "symbol": "symbol6",
  "name": "name4",
  "image": "image2",
  "current_price": 139.5
}
```

