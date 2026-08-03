# Wallet

Manage Digital wallet tokens

```java
WalletApi walletApi = client.getWalletApi();
```

## Class Name

`WalletApi`


# Wallet-Store-Original-Token

Store original wallet token

```java
CompletableFuture<ApiResponse<WalletTokenizedToken>> walletStoreOriginalTokenAsync(
    final String orderId,
    final SaveWalletPaymentTokenRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | The order to store the wallet token against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`SaveWalletPaymentTokenRequest`](../../doc/models/save-wallet-payment-token-request.md) | Body, Optional | Request body containing the wallet token details. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`WalletTokenizedToken`](../../doc/models/wallet-tokenized-token.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
SaveWalletPaymentTokenRequest body = new SaveWalletPaymentTokenRequest.Builder(
    WalletType.APPLE_PAY,
    ApiHelper.deserialize("{\"version\":\"EC_v1\",\"data\":\"base64_encoded_payment_data\",\"signature\":\"base64_encoded_signature\",\"header\":{\"ephemeralPublicKey\":\"base64_encoded_public_key\",\"publicKeyHash\":\"base64_encoded_hash\",\"transactionId\":\"a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6\"}}")
)
.build();

walletApi.walletStoreOriginalTokenAsync(orderId, body).thenAccept(result -> {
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

## Example Response *(as JSON)*

```json
{
  "token": "ctk_abc123kljasds98ds1KJD7",
  "expiresAt": "2027-08-24T14:15:22Z",
  "displayName": "Visa 4242"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

