
# Transaction

A transfer of funds from one party to another.

Available types of transactions are:

- Payment
- Refund
- External

## Class Name

`Transaction`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`PaymentTransaction`](../../../doc/models/payment-transaction.md) | Transaction.fromPaymentTransaction(PaymentTransaction paymentTransaction) |
| [`RefundTransaction`](../../../doc/models/refund-transaction.md) | Transaction.fromRefundTransaction(RefundTransaction refundTransaction) |
| [`ExternalTransaction`](../../../doc/models/external-transaction.md) | Transaction.fromExternalTransaction(ExternalTransaction externalTransaction) |

## PaymentTransaction

### Initialization Code

#### Example

```java
Transaction.fromPaymentTransaction(
        new PaymentTransaction.Builder(
            "pay_s5raFzPCU3yqlVJiTcI7FN",
            Type17.PAYMENT,
            PaymentStatus.AUTHORIZED,
            PaymentInstrument.fromCardPaymentInstrument(
                new CardPaymentInstrument.Builder(
                    PaymentMethod.CARD,
                    new CardInstrumentCardNode.Builder(
                        "ctk_abc123def4567637823727"
                    )
                    .scheme(ApiHelper.deserialize("\"VISA\""))
                    .cardholderFullName("John Doe")
                    .maskedNumber("************1111")
                    .displayName("Visa 1111")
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
            )
        )
        .orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
        .createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .authorizedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .capturedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .canceledAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .hasFailedOver(true)
        .authorizationGroupId("INSURANCE")
        .addressVerificationStatus(AddressVerificationStatus.MATCH)
        .securityCodeStatus(SecurityCodeMatchStatus.MATCH)
        .build()
    )
```

## RefundTransaction

### Initialization Code

#### Example

```java
Transaction.fromRefundTransaction(
        new RefundTransaction.Builder(
            "pay_s5raFzPCU3yqlVJiTcI7FN",
            Type17.PAYMENT,
            RefundStatus.REFUNDED,
            RefundType.FULL,
            RefundMethod.ORIGINAL_PAYMENT_METHOD,
            new RefundTransactionAmount.Builder(
                "USD",
                1000L
            )
            .build(),
            Arrays.asList(
                new RelatedPayment.Builder(
                    "pay_abc123kjhg76asdfgewjhg",
                    new PaymentTransactionRefundedAmount.Builder(
                        "USD",
                        10000L
                    )
                    .build()
                )
                .build()
            ),
            PaymentInstrument.fromCardPaymentInstrument(
                new CardPaymentInstrument.Builder(
                    PaymentMethod.CARD,
                    new CardInstrumentCardNode.Builder(
                        "ctk_abc123def4567637823727"
                    )
                    .scheme(ApiHelper.deserialize("\"VISA\""))
                    .cardholderFullName("John Doe")
                    .maskedNumber("************1111")
                    .displayName("Visa 1111")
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
            )
        )
        .orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
        .createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .processedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .refundedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .build()
    )
```

## ExternalTransaction

### Initialization Code

#### Example

```java
Transaction.fromExternalTransaction(
        new ExternalTransaction.Builder(
            "pay_s5raFzPCU3yqlVJiTcI7FN",
            Type17.PAYMENT,
            "AIG",
            ExternalType.PROXY,
            new Amount.Builder(
                "USD",
                101L
            )
            .build(),
            PaymentInstrument.fromCardPaymentInstrument(
                new CardPaymentInstrument.Builder(
                    PaymentMethod.CARD,
                    new CardInstrumentCardNode.Builder(
                        "ctk_abc123def4567637823727"
                    )
                    .scheme(ApiHelper.deserialize("\"VISA\""))
                    .cardholderFullName("John Doe")
                    .maskedNumber("************1111")
                    .displayName("Visa 1111")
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
            )
        )
        .orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
        .createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .authorizationGroupId("INSURANCE")
        .build()
    )
```

