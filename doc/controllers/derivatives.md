# Derivatives

```csharp
DerivativesController derivativesController = client.DerivativesController;
```

## Class Name

`DerivativesController`

## Methods

* [Derivatives-Tickers](../../doc/controllers/derivatives.md#derivatives-tickers)
* [Derivatives-Exchanges](../../doc/controllers/derivatives.md#derivatives-exchanges)
* [Derivatives-Exchanges-Id](../../doc/controllers/derivatives.md#derivatives-exchanges-id)
* [Derivatives-Exchanges-List](../../doc/controllers/derivatives.md#derivatives-exchanges-list)


# Derivatives-Tickers

This endpoint allows you to **query all the tickers from derivatives exchanges on CoinGecko**

```csharp
DerivativesTickersAsync()
```

## Response Type

[`Task<Models.DerivativesTickersList>`](../../doc/models/derivatives-tickers-list.md)

## Example Usage

```csharp
try
{
    DerivativesTickersList result = await derivativesController.DerivativesTickersAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Derivatives-Exchanges

This endpoint allows you to **query all the derivatives exchanges with related data (ID, name, open interest, ...) on CoinGecko**

```csharp
DerivativesExchangesAsync(
    Models.Order4Enum? order = null,
    int? perPage = null,
    int? page = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order` | [`Order4Enum?`](../../doc/models/order-4-enum.md) | Query, Optional | use this to sort the order of responses, default: open_interest_btc_desc |
| `perPage` | `int?` | Query, Optional | total results per page |
| `page` | `int?` | Query, Optional | page through results, default: 1 |

## Response Type

[`Task<Models.DerivativesExchanges>`](../../doc/models/derivatives-exchanges.md)

## Example Usage

```csharp
try
{
    DerivativesExchanges result = await derivativesController.DerivativesExchangesAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Derivatives-Exchanges-Id

This endpoint allows you to **query the derivatives exchange’s related data (ID, name, open interest, ...) based on the exchanges’ ID**

```csharp
DerivativesExchangesIdAsync(
    string id,
    Models.IncludeTickersEnum? includeTickers = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | derivative exchange ID <br> *refers to [`/derivatives/exchanges/list`](/reference/derivatives-exchanges-list). |
| `includeTickers` | [`IncludeTickersEnum?`](../../doc/models/include-tickers-enum.md) | Query, Optional | include tickers data |

## Response Type

[`Task<Models.DerivativesExchangesID>`](../../doc/models/derivatives-exchanges-id.md)

## Example Usage

```csharp
string id = "binance_futures";
try
{
    DerivativesExchangesID result = await derivativesController.DerivativesExchangesIdAsync(id);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```


# Derivatives-Exchanges-List

This endpoint allows you to **query all the derivatives exchanges with ID and name on CoinGecko**

```csharp
DerivativesExchangesListAsync()
```

## Response Type

[`Task<Models.DerivativesExchangesList>`](../../doc/models/derivatives-exchanges-list.md)

## Example Usage

```csharp
try
{
    DerivativesExchangesList result = await derivativesController.DerivativesExchangesListAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

