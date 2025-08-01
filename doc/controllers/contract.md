# Contract

```csharp
ContractController contractController = client.ContractController;
```

## Class Name

`ContractController`

## Methods

* [Coins-Contract-Address](../../doc/controllers/contract.md#coins-contract-address)
* [Contract-Address-Market-Chart](../../doc/controllers/contract.md#contract-address-market-chart)
* [Contract-Address-Market-Chart-Range](../../doc/controllers/contract.md#contract-address-market-chart-range)


# Coins-Contract-Address

This endpoint allows you to **query all the metadata (image, websites, socials, description, contract address, etc.) and market data (price, ATH, exchange tickers, etc.) of a coin from the CoinGecko coin page based on an asset platform and a particular token contract address**

```csharp
CoinsContractAddressAsync(
    string id,
    string contractAddress)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddress` | `string` | Template, Required | the contract address of token |

## Response Type

[`Task<Models.CoinsDataBase>`](../../doc/models/coins-data-base.md)

## Example Usage

```csharp
string id = "ethereum";
string contractAddress = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48";
try
{
    CoinsDataBase result = await contractController.CoinsContractAddressAsync(
        id,
        contractAddress
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Contract-Address-Market-Chart

This endpoint allows you to **get the historical chart data including time in UNIX, price, market cap and 24hr volume based on asset platform and particular token contract address**

```csharp
ContractAddressMarketChartAsync(
    string id,
    string contractAddress,
    string vsCurrency,
    string days,
    Models.IntervalEnum? interval = null,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list). |
| `contractAddress` | `string` | Template, Required | the contract address of token |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `days` | `string` | Query, Required | data up to number of days ago <br> You may use any integer for number of days |
| `interval` | [`IntervalEnum?`](../../doc/models/interval-enum.md) | Query, Optional | data interval, leave empty for auto granularity Possible value: daily |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.CoinsMarketChart>`](../../doc/models/coins-market-chart.md)

## Example Usage

```csharp
string id = "ethereum";
string contractAddress = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48";
string vsCurrency = "usd";
string days = "1";
try
{
    CoinsMarketChart result = await contractController.ContractAddressMarketChartAsync(
        id,
        contractAddress,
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


# Contract-Address-Market-Chart-Range

This endpoint allows you to **get the historical chart data within certain time range in UNIX along with price, market cap and 24hr volume based on asset platform and particular token contract address**

```csharp
ContractAddressMarketChartRangeAsync(
    string id,
    string contractAddress,
    string vsCurrency,
    int from,
    int to,
    Models.PrecisionEnum? precision = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | asset platform ID <br> *refers to [`/asset_platforms`](/reference/asset-platforms-list) |
| `contractAddress` | `string` | Template, Required | the contract address of token |
| `vsCurrency` | `string` | Query, Required | target currency of market data <br> *refers to [`/simple/supported_vs_currencies`](/reference/simple-supported-currencies). |
| `from` | `int` | Query, Required | starting date in UNIX timestamp |
| `to` | `int` | Query, Required | ending date in UNIX timestamp |
| `precision` | [`PrecisionEnum?`](../../doc/models/precision-enum.md) | Query, Optional | decimal place for currency price value |

## Response Type

[`Task<Models.CoinsMarketChartRange>`](../../doc/models/coins-market-chart-range.md)

## Example Usage

```csharp
string id = "ethereum";
string contractAddress = "0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48";
string vsCurrency = "usd";
int from = 1711929600;
int to = 1712275200;
try
{
    CoinsMarketChartRange result = await contractController.ContractAddressMarketChartRangeAsync(
        id,
        contractAddress,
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

