
# Market Data

coin market data

## Structure

`MarketData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CurrentPrice` | [`CurrentPrice`](../../doc/models/current-price.md) | Optional | coin current price in currency |
| `TotalValueLocked` | [`double?`](../../doc/models/precision-enum.md) | Optional | total value locked |
| `McapToTvlRatio` | [`double?`](../../doc/models/precision-enum.md) | Optional | market cap to total value locked ratio |
| `FdvToTvlRatio` | [`double?`](../../doc/models/precision-enum.md) | Optional | fully diluted valuation to total value locked ratio |
| `Roi` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin return on investment |
| `Ath` | [`Ath`](../../doc/models/ath.md) | Optional | coin all time high (ATH) in currency |
| `AthChangePercentage` | [`AthChangePercentage`](../../doc/models/ath-change-percentage.md) | Optional | coin all time high (ATH) change in percentage |
| `AthDate` | [`AthDate`](../../doc/models/ath-date.md) | Optional | coin all time high (ATH) date |
| `Atl` | [`Atl`](../../doc/models/atl.md) | Optional | coin all time low (atl) in currency |
| `AtlChangePercentage` | [`AtlChangePercentage`](../../doc/models/atl-change-percentage.md) | Optional | coin all time low (atl) change in percentage |
| `AtlDate` | [`AtlDate`](../../doc/models/atl-date.md) | Optional | coin all time low (atl) date |
| `MarketCap` | [`MarketCap`](../../doc/models/market-cap.md) | Optional | coin market cap in currency |
| `MarketCapRank` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `FullyDilutedValuation` | [`FullyDilutedValuation`](../../doc/models/fully-diluted-valuation.md) | Optional | coin fully diluted valuation (fdv) in currency |
| `MarketCapFdvRatio` | [`double?`](../../doc/models/precision-enum.md) | Optional | market cap to fully diluted valuation ratio |
| `TotalVolume` | [`TotalVolume`](../../doc/models/total-volume.md) | Optional | coin total trading volume in currency |
| `High24h` | [`High24h`](../../doc/models/high-24-h.md) | Optional | coin 24hr price high in currency |
| `Low24h` | [`Low24h`](../../doc/models/low-24-h.md) | Optional | coin 24hr price low in currency |
| `PriceChange24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in currency |
| `PriceChangePercentage24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr price change in percentage |
| `PriceChangePercentage7d` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 7d price change in percentage |
| `PriceChangePercentage14d` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 14d price change in percentage |
| `PriceChangePercentage30d` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 30d price change in percentage |
| `PriceChangePercentage60d` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 60d price change in percentage |
| `PriceChangePercentage200d` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 200d price change in percentage |
| `PriceChangePercentage1y` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 1y price change in percentage |
| `MarketCapChange24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in currency |
| `MarketCapChangePercentage24h` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin 24hr market cap change in percentage |
| `PriceChangePercentage1hInCurrency` | [`PriceChangePercentage1hInCurrency`](../../doc/models/price-change-percentage-1-h-in-currency.md) | Optional | coin 1h price change in currency |
| `PriceChangePercentage24hInCurrency` | [`PriceChangePercentage24hInCurrency`](../../doc/models/price-change-percentage-24-h-in-currency.md) | Optional | coin 24hr price change in currency |
| `PriceChangePercentage7dInCurrency` | [`PriceChangePercentage7dInCurrency`](../../doc/models/price-change-percentage-7-d-in-currency.md) | Optional | coin 7d price change in currency |
| `PriceChangePercentage14dInCurrency` | [`PriceChangePercentage14dInCurrency`](../../doc/models/price-change-percentage-14-d-in-currency.md) | Optional | coin 14d price change in currency |
| `PriceChangePercentage30dInCurrency` | [`PriceChangePercentage30dInCurrency`](../../doc/models/price-change-percentage-30-d-in-currency.md) | Optional | coin 30d price change in currency |
| `PriceChangePercentage60dInCurrency` | [`PriceChangePercentage60dInCurrency`](../../doc/models/price-change-percentage-60-d-in-currency.md) | Optional | coin 60d price change in currency |
| `PriceChangePercentage200dInCurrency` | [`PriceChangePercentage200dInCurrency`](../../doc/models/price-change-percentage-200-d-in-currency.md) | Optional | coin 200d price change in currency |
| `PriceChangePercentage1yInCurrency` | [`PriceChangePercentage1yInCurrency`](../../doc/models/price-change-percentage-1-y-in-currency.md) | Optional | coin 1y price change in currency |
| `MarketCapChange24hInCurrency` | [`MarketCapChange24hInCurrency`](../../doc/models/market-cap-change-24-h-in-currency.md) | Optional | coin 24hr market cap change in currency |
| `MarketCapChangePercentage24hInCurrency` | [`MarketCapChangePercentage24hInCurrency`](../../doc/models/market-cap-change-percentage-24-h-in-currency.md) | Optional | coin 24hr market cap change in percentage |
| `TotalSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin total supply |
| `MaxSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin max supply |
| `CirculatingSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin circulating supply |
| `LastUpdated` | `DateTime?` | Optional | coin market data last updated timestamp |

## Example (as JSON)

```json
{
  "current_price": {
    "btc": 92.38,
    "eur": 208.4,
    "usd": 66.46
  },
  "total_value_locked": 93.72,
  "mcap_to_tvl_ratio": 192.88,
  "fdv_to_tvl_ratio": 159.98,
  "roi": 214.72
}
```

