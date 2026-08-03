# Cards

Manage cards

```java
CardsApi cardsApi = client.getCardsApi();
```

## Class Name

`CardsApi`

## Methods

* [Card-Tokenize](../../doc/controllers/cards.md#card-tokenize)
* [External-Card-Tokenize](../../doc/controllers/cards.md#external-card-tokenize)
* [Card-Scheme-Lookup](../../doc/controllers/cards.md#card-scheme-lookup)


# Card-Tokenize

Tokenize a card to use for a later authorization.

Tokenization is useful to prevent other parts system from having to interact with PCI information.

Tokens are single-use and will expire after 15 minutes.

```java
CompletableFuture<ApiResponse<TokenizedCard>> cardTokenizeAsync(
    final String orderId,
    final Card body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`Card`](../../doc/models/card.md) | Body, Optional | Request body containing the card details. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TokenizedCard`](../../doc/models/tokenized-card.md).

## Example Usage

```java
String orderId = "ord_abc123kljasds98ds1KJD7";
Card body = new Card.Builder(
    "John Francis Smith",
    "4761120010000492",
    "11",
    "22",
    "123"
)
.build();

cardsApi.cardTokenizeAsync(orderId, body).thenAccept(result -> {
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
  "scheme": "VISA",
  "cardholderFullName": "Jane Doe",
  "maskedNumber": "************4242",
  "displayName": "Visa 4242",
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US"
  },
  "phone": {
    "phoneNumber": "5551234567",
    "phoneCountryCode": "+1"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# External-Card-Tokenize

Tokenize an externally tokenized data to use for a later authorization.

Tokenization is useful to prevent other parts system from having to interact with PCI information.

Tokens are single-use and will expire after 15 minutes.

Unlike the regular tokenization, this endpoint is used to tokenize data that has already been tokenized by a third party,
such as a payment gateway or a wallet provider. Such data typically billing details too.

This endpoint will return these billing details.

```java
CompletableFuture<ApiResponse<TokenizedCardWithContactData>> externalCardTokenizeAsync(
    final String orderId,
    final ExternallyTokenizedCard body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`ExternallyTokenizedCard`](../../doc/models/externally-tokenized-card.md) | Body, Optional | Request body containing the card details. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`TokenizedCardWithContactData`](../../doc/models/tokenized-card-with-contact-data.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
ExternallyTokenizedCard body = new ExternallyTokenizedCard.Builder(
    "eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlNBLU9BRVAifQ.g1_vaw34y2h...",
    Psp.FLEX_PAY
)
.build();

cardsApi.externalCardTokenizeAsync(orderId, body).thenAccept(result -> {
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
  "scheme": "VISA",
  "cardholderFullName": "Jane Doe",
  "maskedNumber": "************4242",
  "displayName": "Visa 4242",
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US"
  },
  "phone": {
    "phoneNumber": "5551234567",
    "phoneCountryCode": "+1"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Card-Scheme-Lookup

Lookup the card scheme via BIN data.

```java
CompletableFuture<ApiResponse<PaymentsV1SchemesResponse>> cardSchemeLookupAsync(
    final Bin body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Bin`](../../doc/models/bin.md) | Body, Optional | Request body containing the card BIN. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`PaymentsV1SchemesResponse`](../../doc/models/payments-v1-schemes-response.md).

## Example Usage

```java
Bin body = new Bin.Builder(
    "123456"
)
.build();

cardsApi.cardSchemeLookupAsync(body).thenAccept(result -> {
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
  "cardSchemes": [
    "VISA",
    "UATP"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

