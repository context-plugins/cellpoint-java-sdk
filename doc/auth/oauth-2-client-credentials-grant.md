
# OAuth 2 Client Credentials Grant



Documentation for accessing and setting credentials for cpdIssuedJWT.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| OAuthClientId | `String` | OAuth 2 Client ID | `oauthClientId` | `getOauthClientId()` |
| OAuthClientSecret | `String` | OAuth 2 Client Secret | `oauthClientSecret` | `getOauthClientSecret()` |
| OAuthToken | `OauthToken` | Object for storing information about the OAuth token | `oauthToken` | `getOauthToken()` |
| OAuthScopes | `List<OauthScopeCpdIssuedJwt>` | List of scopes that apply to the OAuth token | `oauthScopes` | `getOauthScopes()` |
| OAuthClockSkew | `long` | Clock skew time in seconds applied while checking the OAuth Token expiry. | `oauthClockSkew` | `getOauthClockSkew()` |
| OAuthTokenProvider | `BiFunction<OAuthToken, CpdIssuedJwtCredentials, OAuthToken>` | Registers a callback for oAuth Token Provider used for automatic token fetching/refreshing. | `oauthTokenProvider` | `getOauthTokenProvider()` |
| OAuthOnTokenUpdate | `Consumer<OAuthToken>` | Registers a callback for token update event. | `oauthOnTokenUpdate` | `getOauthOnTokenUpdate()` |



**Note:** Auth credentials can be set using `cpdIssuedJwtCredentials` in the client builder and accessed through `getCpdIssuedJwtCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must initialize the client with *OAuth 2.0 Client Credentials Grant* credentials as shown in the following code snippet. This will fetch the OAuth token automatically when any of the endpoints, requiring *OAuth 2.0 Client Credentials Grant* authentication, are called.

```java
import app.cellpoint.us.api.payments.CellPointApiClient;
import app.cellpoint.us.api.payments.authentication.CpdIssuedJwtModel;
import app.cellpoint.us.api.payments.exceptions.ApiException;
import app.cellpoint.us.api.payments.models.OauthScopeCpdIssuedJwt;
import app.cellpoint.us.api.payments.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;

public class Program {
    public static void main(String[] args) {
        CellPointApiClient client = new CellPointApiClient.Builder()
            .cpdIssuedJwtCredentials(new CpdIssuedJwtModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeCpdIssuedJwt.BUYER,
                        OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
                    ))
                .build())
            .build();
    }
}
```



Your application can also manually provide an OAuthToken using the setter `oauthToken` in `CpdIssuedJwtModel` object. This function takes in an instance of OAuthToken containing information for authorizing client requests and refreshing the token itself.

You must have initialized the client with scopes for which you need permission to access.

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OauthScopeCpdIssuedJwt`](../../doc/models/oauth-scope-cpd-issued-jwt.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `BUYER` | Pay for a created order |
| `DASHBOARDSVIEW` | View dashboards in MSS |
| `DOCUMENT_PROXY` | Transmit card data to third parties |
| `NOTESWRITE` | Able to create notes on orders and transactions |
| `NOTESREAD` | Able to read notes on orders and transactions |
| `ORDERSDOWNLOAD` | Download order data |
| `ORDERSREAD` | Read order details |
| `ORDERSWRITE` | Create,modify, or cancel an order |
| `ORDERSRETRY_FRAUD` | Able to retry a transaction in the fraud review queue |
| `PAYMENTSBULK` | Able to do bulk action on payment transaction |
| `PAYMENTSCANCEL` | Able to do cancel action on a payment transaction |
| `PAYMENTSCAPTURE` | Able to do capture action on a payment transaction |
| `PAYMENTSCAPTURE_EDIT` | Able to edit capture amount in MSS |
| `PAYMENTSDOWNLOAD` | Able to download payment transaction data |
| `PAYMENTSWRITE` | Create a payment transaction for automatic processing |
| `PAYMENTSCLOSE` | Able to close a payment transaction |
| `PAYMENTSCAPTURE_RECONCILE` | Able to view and perform reconcile action on capture transactions in the reconciliation queue |
| `QUEUESEXTERNAL_CANCEL_FAILURE` | Able to view external cancel failure transactions |
| `QUEUESEXTERNAL_CAPTURE_FAILURE` | Able to view external capture failure transactions |
| `QUEUESEXTERNAL_REFUND_FAILURE` | Able to view external refund failure transactions |
| `QUEUESHIGH_VALUE_AUTHORIZED` | Able to view high value authorization transaction |
| `QUEUESINTERNAL_CANCEL_FAILURE` | Able to view internal cancel failure transactions |
| `QUEUESINTERNAL_CAPTURE_FAILURE` | Able to view internal capture failure transactions |
| `QUEUESINTERNAL_REFUND_FAILURE` | Able to view internal refund failure transactions |
| `QUEUESRECONCILIATION_FAILURE` | Able to view reconciliation message failure transaction |
| `REFUNDSBULK` | Able to perform bulk actions on refund transaction |
| `REFUNDSDOWNLOAD` | Able to download refund data |
| `REFUNDSREFUND` | Able to do manual refund action on a refund transaction |
| `REFUNDSWRITE` | Able to create and edit refunds |
| `REFUNDSCLOSE` | Able to close a refund transaction |
| `REFUNDSREFUND_RECONCILE` | Able to view and perform reconcile action on refund transactions in the reconciliation queue |
| `REVIEW_POOLPOSTAUTH_FRAUD_RETRY` | Able to view transactions in the post-auth fraud retry review pool |

### Adding OAuth Token Update Callback

Whenever the OAuth Token gets updated, the provided callback implementation will be executed. For instance, you may use it to store your access token whenever it gets updated.

```java
import app.cellpoint.us.api.payments.CellPointApiClient;
import app.cellpoint.us.api.payments.exceptions.ApiException;
import app.cellpoint.us.api.payments.models.OauthScopeCpdIssuedJwt;
import app.cellpoint.us.api.payments.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;

public class Program {
    public static void main(String[] args) {
        CellPointApiClient client = new CellPointApiClient.Builder()
            .cpdIssuedJwtCredentials(new CpdIssuedJwtModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeCpdIssuedJwt.BUYER,
                        OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
                    ))
                .oauthOnTokenUpdate(oAuthToken -> {
                        // Add the callback handler to perform operations like save to DB or file etc.
                        // It will be triggered whenever the token gets updated
                        saveTokenToDatabase(oAuthToken);
                })
                .build())
            .build();
    }
}
```

### Adding Custom OAuth Token Provider

To authorize a client using a stored access token, set up the `oauthTokenProvider` in `CpdIssuedJwtModel` builder along with the other auth parameters before creating the client:

```java
import app.cellpoint.us.api.payments.CellPointApiClient;
import app.cellpoint.us.api.payments.exceptions.ApiException;
import app.cellpoint.us.api.payments.models.OauthScopeCpdIssuedJwt;
import app.cellpoint.us.api.payments.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;

public class Program {
    public static void main(String[] args) {
        CellPointApiClient client = new CellPointApiClient.Builder()
            .cpdIssuedJwtCredentials(new CpdIssuedJwtModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeCpdIssuedJwt.BUYER,
                        OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
                    ))
                .oauthTokenProvider((lastOAuthToken, credentialsManager) -> {
                        // Add the callback handler to provide a new OAuth token
                        // It will be triggered whenever the lastOAuthToken is undefined or expired
                        OauthToken oAuthToken = loadTokenFromDatabase();
                        if (oAuthToken != null && !credentialsManager.isTokenExpired(oAuthToken)) {
                            return oAuthToken;
                        }
                        return credentialsManager.fetchToken();
                })
                .build())
            .build();
    }
}
```


