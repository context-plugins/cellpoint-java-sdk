
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](../doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| cpdIssuedJwtCredentials | [`CpdIssuedJwtCredentials`](auth/oauth-2-client-credentials-grant.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |
| merchantIssuedJwtCredentials | [`MerchantIssuedJwtCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import app.cellpoint.us.api.payments.CellPointApiClient;
import app.cellpoint.us.api.payments.Environment;
import app.cellpoint.us.api.payments.authentication.CpdIssuedJwtModel;
import app.cellpoint.us.api.payments.authentication.MerchantIssuedJwtModel;
import app.cellpoint.us.api.payments.exceptions.ApiException;
import app.cellpoint.us.api.payments.http.response.ApiResponse;
import app.cellpoint.us.api.payments.models.OauthScopeCpdIssuedJwt;
import app.cellpoint.us.api.payments.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        CellPointApiClient client = new CellPointApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .cpdIssuedJwtCredentials(new CpdIssuedJwtModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeCpdIssuedJwt.BUYER,
                        OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
                    ))
                .build())
            .merchantIssuedJwtCredentials(new MerchantIssuedJwtModel.Builder(
                    "AccessToken"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## CellPoint APIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Apis

| Name | Description | Return Type |
|  --- | --- | --- |
| `getApplePayApi()` | Provides access to ApplePay controller. | `ApplePayApi` |
| `getAuthenticationApi()` | Provides access to Authentication controller. | `AuthenticationApi` |
| `getBulkApi()` | Provides access to Bulk controller. | `BulkApi` |
| `getCardsApi()` | Provides access to Cards controller. | `CardsApi` |
| `getNotesApi()` | Provides access to Notes controller. | `NotesApi` |
| `getOrdersApi()` | Provides access to Orders controller. | `OrdersApi` |
| `getPaymentMethodsApi()` | Provides access to PaymentMethods controller. | `PaymentMethodsApi` |
| `getProxyApi()` | Provides access to Proxy controller. | `ProxyApi` |
| `getTransactionsApi()` | Provides access to Transactions controller. | `TransactionsApi` |
| `getWalletApi()` | Provides access to Wallet controller. | `WalletApi` |
| `getOauthAuthorizationApi()` | Provides access to OauthAuthorization controller. | `OauthAuthorizationApi` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getLoggingConfig()` | Logging Configuration instance. | [`ReadonlyLoggingConfiguration`](../doc/api-logging-configuration.md) |
| `getCpdIssuedJwtCredentials()` | The credentials to use with CpdIssuedJwt. | [`CpdIssuedJwtCredentials`](auth/oauth-2-client-credentials-grant.md) |
| `getMerchantIssuedJwtCredentials()` | The credentials to use with MerchantIssuedJwt. | [`MerchantIssuedJwtCredentials`](auth/oauth-2-bearer-token.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

