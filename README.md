
# Getting Started with CoinGecko Public API V3

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package CoingeckoSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/CoingeckoSDK/1.0.0

## Test the SDK

The generated SDK also contain one or more Tests, which are contained in the Tests project. In order to invoke these test cases, you will need `NUnit 3.0 Test Adapter Extension` for Visual Studio. Once the SDK is complied, the test cases should appear in the Test Explorer window. Here, you can click `Run All` to execute these test cases.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ApiKeyAuthCredentials | [`ApiKeyAuthCredentials`](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| ApiKeyQueryParamCredentials | [`ApiKeyQueryParamCredentials`](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```csharp
using CoinGeckoPublicAPIV3.Standard;
using CoinGeckoPublicAPIV3.Standard.Authentication;

CoinGeckoPublicAPIV3Client client = new CoinGeckoPublicAPIV3Client.Builder()
    .ApiKeyAuthCredentials(
        new ApiKeyAuthModel.Builder(
            "x-cg-demo-api-key"
        )
        .Build())
    .ApiKeyQueryParamCredentials(
        new ApiKeyQueryParamModel.Builder(
            "x_cg_demo_api_key"
        )
        .Build())
    .Build();
```

## Authorization

This API uses the following authentication schemes.

* [`apiKeyAuth (Custom Header Signature)`](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)
* [`apiKeyQueryParam (Custom Query Parameter)`](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/auth/custom-query-parameter.md)

## List of APIs

* [Asset Platforms](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/asset-platforms.md)
* [NF Ts Beta](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/nf-ts-beta.md)
* [Exchange Rates](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/exchange-rates.md)
* [Companies Beta](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/companies-beta.md)
* [Ping](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/ping.md)
* [Simple](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/simple.md)
* [Coins](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/coins.md)
* [Contract](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/contract.md)
* [Categories](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/categories.md)
* [Exchanges](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/exchanges.md)
* [Derivatives](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/derivatives.md)
* [Search](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/search.md)
* [Trending](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/trending.md)
* [Global](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/controllers/global.md)

## SDK Infrastructure

### Configuration

* [HttpClientConfiguration](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiHelper](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/MuHamza30/coin-gecko-dotnet-sdk/tree/1.0.0/doc/unix-date-time-converter.md)

