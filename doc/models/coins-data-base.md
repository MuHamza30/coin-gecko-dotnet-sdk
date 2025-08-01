
# Coins Data Base

## Structure

`CoinsDataBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | coin ID |
| `Symbol` | `string` | Optional | coin symbol |
| `Name` | `string` | Optional | coin name |
| `WebSlug` | `string` | Optional | coin web slug |
| `AssetPlatformId` | `string` | Optional | coin asset platform ID |
| `Platforms` | `Dictionary<string, string>` | Optional | coin asset platform and contract address |
| `DetailPlatforms` | `Dictionary<string, string>` | Optional | detailed coin asset platform and contract address |
| `BlockTimeInMinutes` | [`double?`](../../doc/models/precision-enum.md) | Optional | blockchain block time in minutes |
| `HashingAlgorithm` | `string` | Optional | blockchain hashing algorithm |
| `Categories` | `List<string>` | Optional | coin categories |
| `PreviewListing` | `bool?` | Optional | preview listing coin |
| `PublicNotice` | `string` | Optional | public notice |
| `AdditionalNotices` | `List<string>` | Optional | additional notices |
| `Localization` | `Dictionary<string, string>` | Optional | coin name localization |
| `Description` | `Dictionary<string, string>` | Optional | coin description |
| `Links` | [`Links`](../../doc/models/links.md) | Optional | links |
| `Image` | [`Image`](../../doc/models/image.md) | Optional | coin image url |
| `CountryOrigin` | `string` | Optional | coin country of origin |
| `GenesisDate` | `DateTime?` | Optional | coin genesis date |
| `SentimentVotesUpPercentage` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes up percentage |
| `SentimentVotesDownPercentage` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin sentiment votes down percentage |
| `WatchlistPortfolioUsers` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of users watching this coin in portfolio |
| `MarketCapRank` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin rank by market cap |
| `MarketData` | [`MarketData`](../../doc/models/market-data.md) | Optional | coin market data |
| `CommunityData` | [`CommunityData`](../../doc/models/community-data.md) | Optional | coin community data |
| `DeveloperData` | [`DeveloperData`](../../doc/models/developer-data.md) | Optional | coin developer data |
| `StatusUpdates` | `List<string>` | Optional | coin status updates |
| `LastUpdated` | `DateTime?` | Optional | coin last updated timestamp |
| `Tickers` | [`List<Ticker>`](../../doc/models/ticker.md) | Optional | coin tickers |

## Example (as JSON)

```json
{
  "id": "id0",
  "symbol": "symbol2",
  "name": "name0",
  "web_slug": "web_slug8",
  "asset_platform_id": "asset_platform_id2"
}
```

