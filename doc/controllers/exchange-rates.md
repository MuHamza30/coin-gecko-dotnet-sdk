# Exchange Rates

```csharp
ExchangeRatesController exchangeRatesController = client.ExchangeRatesController;
```

## Class Name

`ExchangeRatesController`


# Exchange-Rates

This endpoint allows you to **query BTC exchange rates with other currencies**

```csharp
ExchangeRatesAsync()
```

## Response Type

[`Task<Models.ExchangeRates>`](../../doc/models/exchange-rates.md)

## Example Usage

```csharp
try
{
    ExchangeRates result = await exchangeRatesController.ExchangeRatesAsync();
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

