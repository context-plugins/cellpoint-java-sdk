
# Order Payment Summary

Summary of an order and all associated transactions.

*This model accepts additional fields of type Object.*

## Structure

`OrderPaymentSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Order` | [`OrderCore`](../../doc/models/order-core.md) | Optional | - | OrderCore getOrder() | setOrder(OrderCore order) |
| `Transactions` | [`List<Transaction>`](../../doc/models/containers/transaction.md) | Optional | A transfer of funds from one party to another.<br><br>Available types of transactions are:<br><br>- Payment<br>- Refund<br>- External | List<Transaction> getTransactions() | setTransactions(List<Transaction> transactions) |
| `AuthorizationGroups` | [`List<AuthorizationGroup1>`](../../doc/models/authorization-group-1.md) | Optional | A means of grouping line items together into separate authorizations. | List<AuthorizationGroup1> getAuthorizationGroups() | setAuthorizationGroups(List<AuthorizationGroup1> authorizationGroups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.AuthorizationGroup1;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.OrderCanceledReason;
import app.cellpoint.us.api.payments.models.OrderCore;
import app.cellpoint.us.api.payments.models.OrderPaymentSummary;
import app.cellpoint.us.api.payments.models.OrderStatus;
import app.cellpoint.us.api.payments.models.OrderStatusType;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.PaymentStatus;
import app.cellpoint.us.api.payments.models.PaymentTransaction;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type16;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import app.cellpoint.us.api.payments.models.containers.Transaction;
import java.io.IOException;
import java.util.Arrays;

OrderPaymentSummary orderPaymentSummary = new OrderPaymentSummary.Builder()
    .order(new OrderCore.Builder(
        "PNR01"
    )
    .id("ord_z9y8x7w6v5u4t3s2r1q0p9")
    .status(new OrderStatus.Builder(
            OrderStatusType.ACTIVE
        )
        .reason(OrderCanceledReason.FULFILLMENT_FAILURE)
        .additionalProperty("state", ApiHelper.deserialize("\"PENDING\""))
        .additionalProperty("description", ApiHelper.deserialize("\"The order failed to be fulfilled.\""))
        .build())
    .hasAcceptedTermsAndConditions(false)
    .orderGroupId("orderGroupId4")
    .createdAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .transactions(Arrays.asList(
        Transaction.fromPaymentTransaction(
            new PaymentTransaction.Builder(
                "id2",
                Type17.PAYMENT,
                PaymentStatus.CLOSED,
                PaymentInstrument.fromCardPaymentInstrument(
                    new CardPaymentInstrument.Builder(
                        PaymentMethod.CARD,
                        new CardInstrumentCardNode.Builder(
                            "token0"
                        )
                        .scheme(ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .cardholderFullName("cardholderFullName6")
                        .maskedNumber("maskedNumber8")
                        .displayName("displayName6")
                        .fundingType(FundingType.CREDIT)
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                        new PostalAddress.Builder(
                            "streetAddress16",
                            "postalCode6",
                            "country6"
                        )
                        .streetAddress2("streetAddress26")
                        .officeBoxNumber("officeBoxNumber6")
                        .locality("locality8")
                        .region("region8")
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                        new Phone.Builder(
                            "phoneNumber0",
                            "phoneCountryCode8"
                        )
                        .isPhoneVerified(false)
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .orderId("orderId0")
            .failure(new TransactionFailure.Builder(
                    FailureModule.PAYMENT_PROCESSOR,
                    FailureCategory.TRANSACTION_ERROR,
                    "reason8",
                    "description4"
                )
                .attemptedAmount(new NonNegativeAmount.Builder(
                        "currency2",
                        82L
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build())
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
            .createdAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .paymentProcessor(new PaymentProcessor.Builder(
                    "name8"
                )
                .mid("mid8")
                .externalTransactionId("externalTransactionId8")
                .authorizationCode("authorizationCode4")
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
            .authorizedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        Transaction.fromPaymentTransaction(
            new PaymentTransaction.Builder(
                "id2",
                Type17.PAYMENT,
                PaymentStatus.CLOSED,
                PaymentInstrument.fromCardPaymentInstrument(
                    new CardPaymentInstrument.Builder(
                        PaymentMethod.CARD,
                        new CardInstrumentCardNode.Builder(
                            "token0"
                        )
                        .scheme(ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .cardholderFullName("cardholderFullName6")
                        .maskedNumber("maskedNumber8")
                        .displayName("displayName6")
                        .fundingType(FundingType.CREDIT)
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                        new PostalAddress.Builder(
                            "streetAddress16",
                            "postalCode6",
                            "country6"
                        )
                        .streetAddress2("streetAddress26")
                        .officeBoxNumber("officeBoxNumber6")
                        .locality("locality8")
                        .region("region8")
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build(),
                        new Phone.Builder(
                            "phoneNumber0",
                            "phoneCountryCode8"
                        )
                        .isPhoneVerified(false)
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .orderId("orderId0")
            .failure(new TransactionFailure.Builder(
                    FailureModule.PAYMENT_PROCESSOR,
                    FailureCategory.TRANSACTION_ERROR,
                    "reason8",
                    "description4"
                )
                .attemptedAmount(new NonNegativeAmount.Builder(
                        "currency2",
                        82L
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build())
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
            .createdAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .paymentProcessor(new PaymentProcessor.Builder(
                    "name8"
                )
                .mid("mid8")
                .externalTransactionId("externalTransactionId8")
                .authorizationCode("authorizationCode4")
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
            .authorizedAt(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    ))
    .authorizationGroups(Arrays.asList(
        new AuthorizationGroup1.Builder(
            "PACKAGE",
            new NonNegativeAmount.Builder(
                "NZD",
                1500L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .externalSupplier("externalSupplier8")
        .statementDescriptor("statementDescriptor0")
        .merchant("merchant0")
        .type(Type16.PAYMENT)
        .transactions(Arrays.asList(
                "pay_a1b2c3d4e5f6g7h8i9j0k1"
            ))
        .skus(Arrays.asList(
                "SKU-001"
            ))
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

