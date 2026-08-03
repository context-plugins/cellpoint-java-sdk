# Apple Pay

```java
ApplePayApi applePayApi = client.getApplePayApi();
```

## Class Name

`ApplePayApi`


# Apple-Pay-Store-Encrypted-Token

**This endpoint is deprecated.**

Stores an Apple Pay token for later use.

```java
CompletableFuture<ApiResponse<AppleTokenizedToken>> applePayStoreEncryptedTokenAsync(
    final String orderId,
    final UUID idempotencyKey,
    final SavePkPaymentTokenRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | The order to store the Apple Pay token against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`SavePkPaymentTokenRequest`](../../doc/models/save-pk-payment-token-request.md) | Body, Optional | RequestBody containing the encrypted Apple Pay token. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AppleTokenizedToken`](../../doc/models/apple-tokenized-token.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
SavePkPaymentTokenRequest body = new SavePkPaymentTokenRequest.Builder(
    "MERCH123",
    new PkPaymentToken.Builder(
        "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6",
        new PkPaymentMethod.Builder()
            .network("Visa")
            .type("debit")
            .build(),
        new PaymentData.Builder(
            "ZGF0YQ==",
            "c2lnbmF0dXJl",
            new PaymentDataHeader.Builder(
                "aGFzaA==",
                "cHVibGljX2tleQ==",
                "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6"
            )
            .build(),
            PaymentDataVersion.EC_V1
        )
        .build()
    )
    .build()
)
.build();

applePayApi.applePayStoreEncryptedTokenAsync(orderId, idempotencyKey, body).thenAccept(result -> {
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
  "displayName": "Visa 4242",
  "orderId": "ord_abc123kljasds98ds1KJD7",
  "scheme": "MASTERCARD"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

