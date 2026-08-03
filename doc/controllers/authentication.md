# Authentication

CellPoint Digital's REST APIs use [OAuth 2.0](https://oauth.net/2/), via the [Private Key JWT flow](https://oauth.net/private-key-jwt/).

```java
AuthenticationApi authenticationApi = client.getAuthenticationApi();
```

## Class Name

`AuthenticationApi`


# Get-Access-Token

Retrieve an Access Token for desired scope using Private Key JWT Flow.

Prerequisites for Private Key JWT Flow:

1. CellPoint must be configured to use merchant's `jwks` (JSON Web Key Set) endpoint to validate Private JWT.

***Flow Diagram***

![diagram_001](media/diagram_001.png)

For more details, see Authorizations for this endpoint below:

```java
CompletableFuture<ApiResponse<TokenPost200Response>> getAccessTokenAsync(
    final String grantType,
    final String clientAssertionType,
    final String clientId,
    final Audience audience,
    final String scope,
    final String clientAssertion)
```

## Authentication

This endpoint requires [merchantIssuedJWT](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grantType` | `String` | Form, Optional | The type of grant requested. This must be `client_credentials`. |
| `clientAssertionType` | `String` | Form, Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. |
| `clientId` | `String` | Form, Optional | The client ID, as provided by Cellpoint. |
| `audience` | [`Audience`](../../doc/models/audience.md) | Form, Optional | The intended audience for the client assertion. |
| `scope` | `String` | Form, Optional | The requested permissions for the client. A space separated list of permissions. |
| `clientAssertion` | `String` | Form, Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TokenPost200Response`](../../doc/models/token-post-200-response.md).

## Example Usage

```java
String grantType = "client_credentials";
String clientAssertionType = "urn:ietf:params:oauth:client-assertion-type:jwt-bearer";
String clientId = "abc93563";
String scope = "orders:read orders:write";
String clientAssertion = "jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4";

authenticationApi.getAccessTokenAsync(grantType, clientAssertionType, clientId, null, scope, clientAssertion).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |

