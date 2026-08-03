# Proxy

Transmit card data to third parties

```java
ProxyApi proxyApi = client.getProxyApi();
```

## Class Name

`ProxyApi`


# Document-Proxy

A client can use this endpoint to transmit card data to a third party. The third party can then use the card data to process a payment on behalf of the client.

The client is never in possession of the card data. The third party is responsible for the security of the card data.

Third parties must be registered with Cellpoint and configured to receive card data from the client.

The client must have a valid access token to use this endpoint.

```java
CompletableFuture<ApiResponse<Void>> documentProxyAsync(
    final String targetHost,
    final String targetEndpoint,
    final String targetAuthentication,
    final String targetJsonPathCardNumber,
    final String targetJsonPathExpiryDate,
    final String targetJsonPathSecurityCode,
    final Object body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `targetHost` | `String` | Header, Required | Host where the request will be forwarded. Must have been previously registered with Cellpoint. |
| `targetEndpoint` | `String` | Header, Required | Endpoint where the request will be forwarded. |
| `targetAuthentication` | `String` | Header, Required | Contains a token which will be used to authenticate the request to the target server. |
| `targetJsonPathCardNumber` | `String` | Header, Required | Contains the JSON Path of the PAN field in the request. In the body, this field should contain the Cellpoint generated token which is associated with the card data. |
| `targetJsonPathExpiryDate` | `String` | Header, Required | Contains the JSON Path of the expiry date field in the request. |
| `targetJsonPathSecurityCode` | `String` | Header, Required | Contains the JSON Path of the security code field in the request. |
| `body` | `Object` | Body, Required | The request body must be a JSON object. The object will be forwarded to the target server, with the paths specified in the headers replaced with the card data. |

## Requires scope

### cpdIssuedJWT

`document-proxy`

## Response Type

**200**: OK - The response will be passed from the target server to the client.

`void`

## Example Usage

```java
String targetHost = "https://api.example.com";
String targetEndpoint = "/purchase/v5";
String targetAuthentication = "eyJhbGciOiJ";
String targetJsonPathCardNumber = "$.purchaseRequest.paymentDetails.cardDetails.cardNumber";
String targetJsonPathExpiryDate = "$.purchaseRequest.paymentDetails.cardDetails.expiryDate";
String targetJsonPathSecurityCode = "$.purchaseRequest.paymentDetails.cardDetails.securityCode";
Object body = ApiHelper.deserialize("{\"purchaseRequest\":{\"paymentDetails\":{\"cardDetails\":{\"cardNumber\":\"cpd_token_abc123def456\",\"expiryDate\":\"1220\"}}}}");

proxyApi.documentProxyAsync(targetHost, targetEndpoint, targetAuthentication, targetJsonPathCardNumber, targetJsonPathExpiryDate, targetJsonPathSecurityCode, body).thenAccept(result -> {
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

