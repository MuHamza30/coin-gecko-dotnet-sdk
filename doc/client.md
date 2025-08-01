
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(100)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| ApiKeyAuthCredentials | [`ApiKeyAuthCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| ApiKeyQueryParamCredentials | [`ApiKeyQueryParamCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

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

## CoinGecko Public API V3Client Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| PingController | Gets PingController controller. |
| SimpleController | Gets SimpleController controller. |
| CoinsController | Gets CoinsController controller. |
| ContractController | Gets ContractController controller. |
| AssetPlatformsController | Gets AssetPlatformsController controller. |
| CategoriesController | Gets CategoriesController controller. |
| ExchangesController | Gets ExchangesController controller. |
| DerivativesController | Gets DerivativesController controller. |
| NFTsBetaController | Gets NFTsBetaController controller. |
| ExchangeRatesController | Gets ExchangeRatesController controller. |
| SearchController | Gets SearchController controller. |
| TrendingController | Gets TrendingController controller. |
| GlobalController | Gets GlobalController controller. |
| CompaniesBetaController | Gets CompaniesBetaController controller. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| ApiKeyAuthCredentials | Gets the credentials to use with ApiKeyAuth. | [`IApiKeyAuthCredentials`](auth/custom-header-signature.md) |
| ApiKeyQueryParamCredentials | Gets the credentials to use with ApiKeyQueryParam. | [`IApiKeyQueryParamCredentials`](auth/custom-query-parameter.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the CoinGecko Public API V3Client using the values provided for the builder. | `Builder` |

## CoinGecko Public API V3Client Builder Class

Class to build instances of CoinGecko Public API V3Client.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `ApiKeyAuthCredentials(Action<ApiKeyAuthModel.Builder> action)` | Sets credentials for ApiKeyAuth. | `Builder` |
| `ApiKeyQueryParamCredentials(Action<ApiKeyQueryParamModel.Builder> action)` | Sets credentials for ApiKeyQueryParam. | `Builder` |

