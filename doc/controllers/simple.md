# Simple

```csharp
SimpleController simpleController = client.SimpleController;
```

## Class Name

`SimpleController`

## Methods

* [Simple-Price](../../doc/controllers/simple.md#simple-price)
* [Simple-Token-Price](../../doc/controllers/simple.md#simple-token-price)
* [Simple-Supported-Currencies](../../doc/controllers/simple.md#simple-supported-currencies)


# Simple-Price

This endpoint allows you to **query the prices of one or more coins by using their unique Coin API IDs**

```csharp
SimplePriceAsync(
    string vsCurrencies,
    string ids = null,
    string names = null,
    string symbols = null,
    Models.IncludeTokensEnum? includeTokens = null,
    bool? includeMarketCap = null,
    bool? include24hrVol = null,
    bool? include24hrChange = null,
    bool? includeLastUpdatedAt = null,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `vsCurrencies` | `string` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `ids` | `string` | Query, Optional | coins' IDs, comma-separated if querying more than 1 coin. <br> *refers to [`/coins/list`](/reference/coins-list). |
| `names` | `string` | Query, Optional | coins' names, comma-separated if querying more than 1 coin. |
| `symbols` | `string` | Query, Optional | coins' symbols, comma-separated if querying more than 1 coin. |
| `includeTokens` | [`IncludeTokensEnum?`](../../doc/models/include-tokens-enum.md) | Query, Optional | for `symbols` lookups, specify `all` to include all matching tokens <br> Default `top` returns top-ranked tokens (by market cap or volume) |
| `includeMarketCap` | `bool?` | Query, Optional | include market capitalization, default: false |
| `include24hrVol` | `bool?` | Query, Optional | include 24hr volume, default: false |
| `include24hrChange` | `bool?` | Query, Optional | include 24hr change, default: false |
| `includeLastUpdatedAt` | `bool?` | Query, Optional | include last updated price time in UNIX, default: false |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.SimplePrice>`](../../doc/models/simple-price.md)

## Example Usage

```csharp
string vsCurrencies = "usd";
string ids = "bitcoin";
string names = "Bitcoin";
string symbols = "btc";
try
{
    SimplePrice result = await simpleController.SimplePriceAsync(
        vsCurrencies,
        ids,
        names,
        symbols
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Simple-Token-Price

This endpoint allows you to **query one or more token prices using their token contract addresses**

```csharp
SimpleTokenPriceAsync(
    string id,
    string contractAddresses,
    string vsCurrencies,
    bool? includeMarketCap = null,
    bool? include24hrVol = null,
    bool? include24hrChange = null,
    bool? includeLastUpdatedAt = null,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform's ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddresses` | `string` | Query, Required | the contract address of a token |
| `vsCurrencies` | `string` | Query, Required | target currency of coins, comma-separated if querying more than 1 currency. <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `includeMarketCap` | `bool?` | Query, Optional | include market capitalization, default: false |
| `include24hrVol` | `bool?` | Query, Optional | include 24hr volume, default: false |
| `include24hrChange` | `bool?` | Query, Optional | include 24hr change <br> default: false |
| `includeLastUpdatedAt` | `bool?` | Query, Optional | include last updated price time in UNIX , default: false |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.SimpleTokenPrice>`](../../doc/models/simple-token-price.md)

## Example Usage

```csharp
string id = "ethereum";
string contractAddresses = "0x2260fac5e5542a773aa44fbcfedf7c193bc2c599";
string vsCurrencies = "usd";
try
{
    SimpleTokenPrice result = await simpleController.SimpleTokenPriceAsync(
        id,
        contractAddresses,
        vsCurrencies
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Simple-Supported-Currencies

This endpoint allows you to **query all the supported currencies on CoinGecko**

```csharp
SimpleSupportedCurrenciesAsync()
```

## Response Type

`Task<List<string>>`

## Example Usage

```csharp
try
{
    List<string> result = await simpleController.SimpleSupportedCurrenciesAsync();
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
  "btc",
  "eth",
  "ltc",
  "bch",
  "bnb",
  "eos",
  "xrp",
  "xlm",
  "link",
  "dot",
  "yfi",
  "usd",
  "aed",
  "ars",
  "aud",
  "bdt",
  "bhd",
  "bmd",
  "brl",
  "cad",
  "chf",
  "clp",
  "cny",
  "czk",
  "dkk",
  "eur",
  "gbp",
  "gel",
  "hkd",
  "huf",
  "idr",
  "ils",
  "inr",
  "jpy",
  "krw",
  "kwd",
  "lkr",
  "mmk",
  "mxn",
  "myr",
  "ngn",
  "nok",
  "nzd",
  "php",
  "pkr",
  "pln",
  "rub",
  "sar",
  "sek",
  "sgd",
  "thb",
  "try",
  "twd",
  "uah",
  "vef",
  "vnd",
  "zar",
  "xdr",
  "xag",
  "xau",
  "bits",
  "sats"
]
```

