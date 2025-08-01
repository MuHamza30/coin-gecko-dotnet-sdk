
# NFT Data

## Structure

`NFTData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | NFT collection ID |
| `ContractAddress` | `string` | Optional | NFT collection contract address |
| `AssetPlatformId` | `string` | Optional | NFT collection asset platform ID |
| `Name` | `string` | Optional | NFT collection name |
| `Symbol` | `string` | Optional | NFT collection symbol |
| `Image` | [`Image3`](../../doc/models/image-3.md) | Optional | NFT collection image url |
| `BannerImage` | [`BannerImage`](../../doc/models/banner-image.md) | Optional | NFT collection banner image url |
| `Description` | `string` | Optional | NFT collection description |
| `NativeCurrency` | `string` | Optional | NFT collection native currency |
| `NativeCurrencySymbol` | `string` | Optional | NFT collection native currency symbol |
| `MarketCapRank` | [`double?`](../../doc/models/precision-enum.md) | Optional | coin market cap rank |
| `FloorPrice` | [`FloorPrice`](../../doc/models/floor-price.md) | Optional | NFT collection floor price |
| `MarketCap` | [`MarketCap2`](../../doc/models/market-cap-2.md) | Optional | NFT collection market cap |
| `Volume24h` | [`Volume24h`](../../doc/models/volume-24-h.md) | Optional | NFT collection volume in 24 hours |
| `FloorPriceInUsd24hPercentageChange` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection floor price in usd 24 hours percentage change |
| `FloorPrice24hPercentageChange` | [`FloorPrice24hPercentageChange`](../../doc/models/floor-price-24-h-percentage-change.md) | Optional | - |
| `MarketCap24hPercentageChange` | [`MarketCap24hPercentageChange`](../../doc/models/market-cap-24-h-percentage-change.md) | Optional | NFT collection market cap 24 hours percentage change |
| `Volume24hPercentageChange` | [`Volume24hPercentageChange`](../../doc/models/volume-24-h-percentage-change.md) | Optional | NFT collection volume in 24 hours percentage change |
| `NumberOfUniqueAddresses` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs |
| `NumberOfUniqueAddresses24hPercentageChange` | [`double?`](../../doc/models/precision-enum.md) | Optional | number of unique address owning the NFTs 24 hours percentage change |
| `VolumeInUsd24hPercentageChange` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection volume in usd 24 hours percentage change |
| `TotalSupply` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection total supply |
| `OneDaySales` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales |
| `OneDaySales24hPercentageChange` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection one day sales 24 hours percentage change |
| `OneDayAverageSalePrice` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price |
| `OneDayAverageSalePrice24hPercentageChange` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection one day average sale price 24 hours percentage change |
| `Links` | [`Links1`](../../doc/models/links-1.md) | Optional | NFT collection links |
| `FloorPrice7dPercentageChange` | [`FloorPrice7dPercentageChange`](../../doc/models/floor-price-7-d-percentage-change.md) | Optional | NFT collection floor price 7 days percentage change |
| `FloorPrice14dPercentageChange` | [`FloorPrice14dPercentageChange`](../../doc/models/floor-price-14-d-percentage-change.md) | Optional | NFT collection floor price 14 days percentage change |
| `FloorPrice30dPercentageChange` | [`FloorPrice30dPercentageChange`](../../doc/models/floor-price-30-d-percentage-change.md) | Optional | NFT collection floor price 30 days percentage change |
| `FloorPrice60dPercentageChange` | [`FloorPrice60dPercentageChange`](../../doc/models/floor-price-60-d-percentage-change.md) | Optional | NFT collection floor price 60 days percentage change |
| `FloorPrice1yPercentageChange` | [`FloorPrice1yPercentageChange`](../../doc/models/floor-price-1-y-percentage-change.md) | Optional | NFT collection floor price 1 year percentage change |
| `Explorers` | [`List<Explorer>`](../../doc/models/explorer.md) | Optional | NFT collection block explorers links |
| `UserFavoritesCount` | [`double?`](../../doc/models/precision-enum.md) | Optional | NFT collection user favorites count |
| `Ath` | [`Ath1`](../../doc/models/ath-1.md) | Optional | NFT collection all time highs |
| `AthChangePercentage` | [`AthChangePercentage1`](../../doc/models/ath-change-percentage-1.md) | Optional | NFT collection all time highs change percentage |
| `AthDate` | [`AthDate1`](../../doc/models/ath-date-1.md) | Optional | NFT collection all time highs date |

## Example (as JSON)

```json
{
  "id": "id0",
  "contract_address": "contract_address4",
  "asset_platform_id": "asset_platform_id2",
  "name": "name0",
  "symbol": "symbol2"
}
```

