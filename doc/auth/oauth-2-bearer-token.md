
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for merchantIssuedJWT.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| AccessToken | `String` | The OAuth 2.0 Access Token to use for API requests. | `accessToken` | `getAccessToken()` |



**Note:** Auth credentials can be set using `merchantIssuedJwtCredentials` in the client builder and accessed through `getMerchantIssuedJwtCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import app.cellpoint.us.api.payments.CellPointApiClient;
import app.cellpoint.us.api.payments.authentication.MerchantIssuedJwtModel;

public class Program {
    public static void main(String[] args) {
        CellPointApiClient client = new CellPointApiClient.Builder()
            .merchantIssuedJwtCredentials(new MerchantIssuedJwtModel.Builder(
                    "AccessToken"
                )
                .build())
            .build();
    }
}
```


