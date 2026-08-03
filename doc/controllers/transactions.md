# Transactions

Manages Transactions created to pay for Orders.

```java
TransactionsApi transactionsApi = client.getTransactionsApi();
```

## Class Name

`TransactionsApi`

## Methods

* [Authorize](../../doc/controllers/transactions.md#authorize)
* [Order-Refund](../../doc/controllers/transactions.md#order-refund)
* [Transaction-Retry-Failed-Refund](../../doc/controllers/transactions.md#transaction-retry-failed-refund)
* [Transaction-Retry-Refund](../../doc/controllers/transactions.md#transaction-retry-refund)
* [Transaction-Close-Refund](../../doc/controllers/transactions.md#transaction-close-refund)
* [Transaction-Capture](../../doc/controllers/transactions.md#transaction-capture)
* [Transaction-Cancel](../../doc/controllers/transactions.md#transaction-cancel)
* [Transaction-Close](../../doc/controllers/transactions.md#transaction-close)
* [Action-Completed](../../doc/controllers/transactions.md#action-completed)
* [Post-Auth-Fraud-Check](../../doc/controllers/transactions.md#post-auth-fraud-check)
* [Payments](../../doc/controllers/transactions.md#payments)


# Authorize

Authorize a payment for an order.

A `payment instrument` (specific instance of a payment method) must be specified.

```java
CompletableFuture<ApiResponse<AuthorizeOrderByIdPost201Response>> authorizeAsync(
    final String orderId,
    final UUID idempotencyKey,
    final Authorization body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to authorize a payment against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Authorization`](../../doc/models/authorization.md) | Body, Optional | Request body containing the payment details. |

## Requires scope

### cpdIssuedJWT

`payments:write`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`AuthorizeOrderByIdPost201Response`](../../doc/models/authorize-order-by-id-post-201-response.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
Authorization body = new Authorization.Builder(
    AuthorizationPaymentInstrument.fromCardPaymentInstrument(
        new CardPaymentInstrument.Builder(
            PaymentMethod.CARD,
            new CardInstrumentCardNode.Builder(
                "ctk_1234567890123456jhdg35"
            )
            .scheme(ApiHelper.deserialize("\"VISA\""))
            .cardholderFullName("Jane Doe")
            .build(),
            new PostalAddress.Builder(
                "123 Main Street",
                "94107",
                "US"
            )
            .locality("San Francisco")
            .region("CA")
            .build(),
            new Phone.Builder(
                "5555555555",
                "+1"
            )
            .build()
        )
        .build()
    ),
    true
)
.amount(new NonNegativeAmount.Builder(
        "USD",
        1000L
    )
    .build())
.custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
.build();

transactionsApi.authorizeAsync(orderId, idempotencyKey, body).thenAccept(result -> {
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


# Order-Refund

Refund an order.

This API call will refund money for the transaction(s) on an order.

```java
CompletableFuture<ApiResponse<Object>> orderRefundAsync(
    final String orderId,
    final UUID idempotencyKey,
    final RefundRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`RefundRequest`](../../doc/models/refund-request.md) | Body, Optional | Request body containing the refund details. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
RefundRequest body = new RefundRequest.Builder(
    RefundType.FULL,
    new NonNegativeAmount.Builder(
        "USD",
        10000L
    )
    .build()
)
.reason(new RefundReason.Builder(
        "FULL_REFUND",
        "Customer requested a full refund for order #12345"
    )
    .build())
.channel("AZH")
.note("Customer requested a full refund for order #12345")
.custom(new LinkedHashMap<String, Object>() {{
        put("internal_reason_code", ApiHelper.deserialize("{\"value\":\"12345\",\"description\":\"Reason code provided by the merchant\"}"));
    }})
.build();

transactionsApi.orderRefundAsync(orderId, idempotencyKey, body).thenAccept(result -> {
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


# Transaction-Retry-Failed-Refund

Retries a refund transaction with the given transaction id.

```java
CompletableFuture<ApiResponse<RetryRefundResponse>> transactionRetryFailedRefundAsync(
    final String refundId,
    final UUID idempotencyKey,
    final PaymentsV1RefundsRetryFailedRefundsRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refundId` | `String` | Template, Required | Refund transaction the retry is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1RefundsRetryFailedRefundsRequest`](../../doc/models/payments-v1-refunds-retry-failed-refunds-request.md) | Body, Optional | Refund retry request body. |

## Requires scope

### cpdIssuedJWT

`refunds:write`

## Response Type

**200**: Retry scheduled

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RetryRefundResponse`](../../doc/models/retry-refund-response.md).

## Example Usage

```java
String refundId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
PaymentsV1RefundsRetryFailedRefundsRequest body = new PaymentsV1RefundsRetryFailedRefundsRequest.Builder()
    .note("Retrying refund due to previous failure")
    .build();

transactionsApi.transactionRetryFailedRefundAsync(refundId, idempotencyKey, body).thenAccept(result -> {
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Retry-Refund

Retries a refund transaction with the given transaction id.

```java
CompletableFuture<ApiResponse<RetryRefundResponse>> transactionRetryRefundAsync(
    final String orderId,
    final String refundId,
    final UUID idempotencyKey,
    final PaymentsV1OrdersPaymentsRetryFailedRefundsRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `refundId` | `String` | Template, Required | Refund transaction the retry is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1OrdersPaymentsRetryFailedRefundsRequest`](../../doc/models/payments-v1-orders-payments-retry-failed-refunds-request.md) | Body, Optional | Refund retry request body. |

## Requires scope

### cpdIssuedJWT

`refunds:write`

## Response Type

**200**: Retry scheduled

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RetryRefundResponse`](../../doc/models/retry-refund-response.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
String refundId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
PaymentsV1OrdersPaymentsRetryFailedRefundsRequest body = new PaymentsV1OrdersPaymentsRetryFailedRefundsRequest.Builder()
    .note("Retrying refund due to previous failure")
    .build();

transactionsApi.transactionRetryRefundAsync(orderId, refundId, idempotencyKey, body).thenAccept(result -> {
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Close-Refund

Close the refund transaction that has previously failed to avoid its stagnation in review pools.

```java
CompletableFuture<ApiResponse<CloseRefundResponse>> transactionCloseRefundAsync(
    final String refundId,
    final UUID idempotencyKey,
    final PaymentsV1RefundsClosuresRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refundId` | `String` | Template, Required | Refund transaction the refund closure is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1RefundsClosuresRequest`](../../doc/models/payments-v1-refunds-closures-request.md) | Body, Optional | Refund closure request body. |

## Requires scope

### cpdIssuedJWT

`refunds:close`

## Response Type

**200**: Refund closed

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CloseRefundResponse`](../../doc/models/close-refund-response.md).

## Example Usage

```java
String refundId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
PaymentsV1RefundsClosuresRequest body = new PaymentsV1RefundsClosuresRequest.Builder()
    .note("Closing the refund")
    .build();

transactionsApi.transactionCloseRefundAsync(refundId, idempotencyKey, body).thenAccept(result -> {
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Capture

Manually retry a failed capture of a transaction.

```java
CompletableFuture<ApiResponse<CapturePaymentResponse>> transactionCaptureAsync(
    final String orderId,
    final String transactionId,
    final UUID idempotencyKey,
    final Capture body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `String` | Template, Required | Transaction the capture is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Capture`](../../doc/models/capture.md) | Body, Optional | Capture request body. |

## Requires scope

### cpdIssuedJWT

`payments:capture`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CapturePaymentResponse`](../../doc/models/capture-payment-response.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
String transactionId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
Capture body = new Capture.Builder(
    new NonNegativeAmount.Builder(
        "USD",
        101L
    )
    .build()
)
.note("This is a note about the capture.")
.build();

transactionsApi.transactionCaptureAsync(orderId, transactionId, idempotencyKey, body).thenAccept(result -> {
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Transaction-Cancel

Manually retry a failed cancellation of a transaction.

```java
CompletableFuture<ApiResponse<CancelledPaymentTransactions>> transactionCancelAsync(
    final String orderId,
    final String transactionId,
    final UUID idempotencyKey,
    final Cancel body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order associated with transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `String` | Template, Required | Transaction to cancel.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Cancel`](../../doc/models/cancel.md) | Body, Optional | Request body containing the cancellation details. |

## Requires scope

### cpdIssuedJWT

`payments:cancel`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`CancelledPaymentTransactions`](../../doc/models/cancelled-payment-transactions.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
String transactionId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
Cancel body = new Cancel.Builder()
    .note("This is a note about the cancel.")
    .custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
    .build();

transactionsApi.transactionCancelAsync(orderId, transactionId, idempotencyKey, body).thenAccept(result -> {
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


# Transaction-Close

Close the transaction that has previously failed to avoid its stagnation in review pools.

```java
CompletableFuture<ApiResponse<ClosedPaymentTransactions>> transactionCloseAsync(
    final String orderId,
    final String transactionId,
    final UUID idempotencyKey,
    final Close body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order associated with transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `String` | Template, Required | Transaction to close.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Close`](../../doc/models/close.md) | Body, Optional | Request body containing the cancellation details. |

## Requires scope

### cpdIssuedJWT

`payments:close`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ClosedPaymentTransactions`](../../doc/models/closed-payment-transactions.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
String transactionId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
Close body = new Close.Builder()
    .note("This is a note about the closure.")
    .custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
    .build();

transactionsApi.transactionCloseAsync(orderId, transactionId, idempotencyKey, body).thenAccept(result -> {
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


# Action-Completed

Notify the backend that an action has been completed.

```java
CompletableFuture<ApiResponse<ActionCompletionResponse>> actionCompletedAsync(
    final String orderId,
    final String transactionId,
    final UUID idempotencyKey)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order the action completion is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `String` | Template, Required | Transaction the action completion is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**201**: Action completed

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`ActionCompletionResponse`](../../doc/models/action-completion-response.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
String transactionId = "pay_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");

transactionsApi.actionCompletedAsync(orderId, transactionId, idempotencyKey).thenAccept(result -> {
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


# Post-Auth-Fraud-Check

This triggers post auth fraud check for a given order. Note that the transactions of the order
should have last fraud event as FraudPreAuthCheckTechnicalErrorEvent

```java
CompletableFuture<ApiResponse<Void>> postAuthFraudCheckAsync(
    final String orderId,
    final UUID idempotencyKey)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to trigger post auth fraud check for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |

## Requires scope

### cpdIssuedJWT

`orders:retry_fraud`, `review_pool:postauth_fraud_retry`

## Response Type

**204**: No Content

`void`

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");

transactionsApi.postAuthFraudCheckAsync(orderId, idempotencyKey).thenAccept(result -> {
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Payments

Triggers reconciliation for a specific payment method.

```java
CompletableFuture<ApiResponse<Void>> paymentsAsync(
    final String transactionId)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionId` | `String` | Template, Required | Transaction the that we want to trigger reconciliation for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`payments:capture_reconcile`, `refunds:refund_reconcile`

## Response Type

**200**: OK

`void`

## Example Usage

```java
String transactionId = "pay_s5raFzPCU3yqlVJiTcI7FN";

transactionsApi.paymentsAsync(transactionId).thenAccept(result -> {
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
| 404 | Resource Not Found | `ApiException` |

