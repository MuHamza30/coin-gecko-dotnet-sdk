# Coins

```csharp
CoinsController coinsController = client.CoinsController;
```

## Class Name

`CoinsController`

## Methods

* [Coins-List](../../doc/controllers/coins.md#coins-list)
* [Coins-Markets](../../doc/controllers/coins.md#coins-markets)
* [Coins-Id](../../doc/controllers/coins.md#coins-id)
* [Coins-Id-Tickers](../../doc/controllers/coins.md#coins-id-tickers)
* [Coins-Id-History](../../doc/controllers/coins.md#coins-id-history)
* [Coins-Id-Market-Chart](../../doc/controllers/coins.md#coins-id-market-chart)
* [Coins-Id-Market-Chart-Range](../../doc/controllers/coins.md#coins-id-market-chart-range)
* [Coins-Id-Ohlc](../../doc/controllers/coins.md#coins-id-ohlc)


# Coins-List

This endpoint allows you to **query all the supported coins on CoinGecko with coins ID, name and symbol**

```csharp
CoinsListAsync(
    bool? includePlatform = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `includePlatform` | `bool?` | Query, Optional | include platform and token's contract addresses, default: false |

## Response Type

[`Task<List<Models.CoinsList>>`](../../doc/models/coins-list.md)

## Example Usage

```csharp
try
{
    List<CoinsList> result = await coinsController.CoinsListAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response *(as JSON)*

```json
[
  {
    "id": "0chain",
    "symbol": "zcn",
    "name": "Zus",
    "platforms": {
      "ethereum": "0xb9ef770b6a5e12e45983c5d80545258aa38f3b78",
      "polygon-pos": "0x8bb30e0e67b11b978a5040144c410e1ccddcba30"
    }
  },
  {
    "id": "01coin",
    "symbol": "zoc",
    "name": "01coin",
    "platforms": {}
  }
]
```


# Coins-Markets

This endpoint allows you to **query all the supported coins with price, market cap, volume and market related data**

```csharp
CoinsMarketsAsync(
    string vsCurrency,
    string ids = null,
    string names = null,
    string symbols = null,
    Models.IncludeTokensEnum? includeTokens = null,
    string category = null,
    Models.OrderEnum? order = null,
    int? perPage = null,
    int? page = null,
    bool? sparkline = null,
    string priceChangePercentage = null,
    Models.LocaleEnum? locale = null,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vsCurrency` | `string` | Query, Required | target currency of coins and market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `string` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `string` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `string` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `includeTokens` | [`IncludeTokensEnum?`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `category` | `string` | Query, Optional | filter based on coins' category <br> *refers to [`/coins/categories/list`](/reference/coins-categories-list). |
| `order` | [`OrderEnum?`](../../doc/models/order-enum.md) | Query, Optional | sort result by field, default: market_cap_desc |
| `perPage` | `int?` | Query, Optional | total results per page, default: 100 <br> Valid values: 1...250 |
| `page` | `int?` | Query, Optional | page through results, default: 1 |
| `sparkline` | `bool?` | Query, Optional | include sparkline 7 days data, default: false |
| `priceChangePercentage` | `string` | Query, Optional | include price change percentage timeframe, comma-separated if query more than 1 price change percentage timeframe <br> Valid values: 1h, 24h, 7d, 14d, 30d, 200d, 1y |
| `locale` | [`LocaleEnum?`](../../doc/models/locale-enum.md) | Query, Optional | language background, default: en |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.CoinsMarkets>`](../../doc/models/coins-markets.md)

## Example Usage

```csharp
string vsCurrency = "usd";
string ids = "bitcoin";
string names = "Bitcoin";
string symbols = "btc";
string category = "layer-1";
string priceChangePercentage = "1h";
try
{
    CoinsMarkets result = await coinsController.CoinsMarketsAsync(
        vsCurrency,
        ids,
        names,
        symbols,
        null,
        category,
        null,
        null,
        null,
        null,
        priceChangePercentage
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Id

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on a particular coin ID**

```csharp
CoinsIdAsync(
    string id,
    bool? localization = null,
    bool? tickers = null,
    bool? marketData = null,
    bool? communityData = null,
    bool? developerData = null,
    bool? sparkline = null,
    Models.DexPairFormatEnum? dexPairFormat = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `localization` | `bool?` | Query, Optional | include all the localized languages in the response, default: true |
| `tickers` | `bool?` | Query, Optional | include tickers data, default: true |
| `marketData` | `bool?` | Query, Optional | include market data, default: true |
| `communityData` | `bool?` | Query, Optional | include community data, default: true |
| `developerData` | `bool?` | Query, Optional | include developer data, default: true |
| `sparkline` | `bool?` | Query, Optional | include sparkline 7 days data, default: false |
| `dexPairFormat` | [`DexPairFormatEnum?`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`Task<Models.CoinsDataBase>`](../../doc/models/coins-data-base.md)

## Example Usage

```csharp
string id = "bitcoin";
try
{
    CoinsDataBase result = await coinsController.CoinsIdAsync(id);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Id-Tickers

This endpoint allows you to **query the coin tickers on both centralized exchange (CEX) and decentralized exchange (DEX) based on a particular coin ID**

```csharp
CoinsIdTickersAsync(
    string id,
    string exchangeIds = null,
    bool? includeExchangeLogo = null,
    int? page = null,
    Models.Order1Enum? order = null,
    bool? depth = null,
    Models.DexPairFormatEnum? dexPairFormat = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `exchangeIds` | `string` | Query, Optional | exchange ID <br> *refers to [`/exchanges/list`](/reference/exchanges-list). |
| `includeExchangeLogo` | `bool?` | Query, Optional | include exchange logo, default: false |
| `page` | `int?` | Query, Optional | page through results |
| `order` | [`Order1Enum?`](../../doc/models/order-1-enum.md) | Query, Optional | use this to sort the order of responses, default: trust_score_desc |
| `depth` | `bool?` | Query, Optional | include 2% orderbook depth, ie. `cost_to_move_up_usd` and `cost_to_move_down_usd` <br> Default: false |
| `dexPairFormat` | [`DexPairFormatEnum?`](../../doc/models/dex-pair-format-enum.md) | Query, Optional | set to `symbol` to display DEX pair base and target as symbols, default: `contract_address` |

## Response Type

[`Task<Models.CoinsTickers>`](../../doc/models/coins-tickers.md)

## Example Usage

```csharp
string id = "bitcoin";
string exchangeIds = "binance";
try
{
    CoinsTickers result = await coinsController.CoinsIdTickersAsync(
        id,
        exchangeIds
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Id-History

This endpoint allows you to **query the historical data (price, market cap, 24hrs volume, ...) at a given date for a coin based on a particular coin ID**

```csharp
CoinsIdHistoryAsync(
    string id,
    string date,
    bool? localization = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `date` | `string` | Query, Required | the date of data snapshot <br> Format: `dd-mm-yyyy` |
| `localization` | `bool?` | Query, Optional | include all the localized languages in response, default: true |

## Response Type

[`Task<Models.CoinsHistoricalData>`](../../doc/models/coins-historical-data.md)

## Example Usage

```csharp
string id = "bitcoin";
string date = "30-12-2023";
try
{
    CoinsHistoricalData result = await coinsController.CoinsIdHistoryAsync(
        id,
        date
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Id-Market-Chart

This endpoint allows you to **get the historical chart data of a coin including time in UNIX, price, market cap and 24hr volume based on particular coin ID**

```csharp
CoinsIdMarketChartAsync(
    string id,
    string vsCurrency,
    string days,
    Models.IntervalEnum? interval = null,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `string` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum?`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.CoinsMarketChart>`](../../doc/models/coins-market-chart.md)

## Example Usage

```csharp
string id = "bitcoin";
string vsCurrency = "usd";
string days = "1";
try
{
    CoinsMarketChart result = await coinsController.CoinsIdMarketChartAsync(
        id,
        vsCurrency,
        days
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Id-Market-Chart-Range

This endpoint allows you to **get the historical chart data of a coin within certain time range in UNIX along with price, market cap and 24hr volume based on particular coin ID**

```csharp
CoinsIdMarketChartRangeAsync(
    string id,
    string vsCurrency,
    int from,
    int to,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `from` | `int` | Query, Required | starting date in UNIX timestamp |
| `to` | `int` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.CoinsMarketChartRange>`](../../doc/models/coins-market-chart-range.md)

## Example Usage

```csharp
string id = "bitcoin";
string vsCurrency = "usd";
int from = 1711929600;
int to = 1712275200;
try
{
    CoinsMarketChartRange result = await coinsController.CoinsIdMarketChartRangeAsync(
        id,
        vsCurrency,
        from,
        to
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Coins-Id-Ohlc

This endpoint allows you to **get the OHLC chart (Open, High, Low, Close) of a coin based on particular coin ID**

```csharp
CoinsIdOhlcAsync(
    string id,
    string vsCurrency,
    Models.DaysEnum days,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | coin ID <br> *refers to [`/coins/list`](/reference/coins-list). |
| `vsCurrency` | `string` | Query, Required | target currency of price data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | [`DaysEnum`](../../doc/models/days-enum.md) | Query, Required | data up to number of days ago |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

`Task<List<List<double>>>`

## Example Usage

```csharp
string id = "bitcoin";
string vsCurrency = "usd";
DaysEnum days = DaysEnum.Enum1;
try
{
    List<List<double>> result = await coinsController.CoinsIdOhlcAsync(
        id,
        vsCurrency,
        days
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
[
  [
    1709395200000,
    61942,
    62211,
    61721,
    61845
  ],
  [
    1709409600000,
    61828,
    62139,
    61726,
    62139
  ],
  [
    1709424000000,
    62171,
    62210,
    61821,
    62068
  ]
]
```

