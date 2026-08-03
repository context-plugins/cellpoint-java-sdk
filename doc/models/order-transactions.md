
# Order Transactions

List of transactions associated with an order.

*This model accepts additional fields of type Object.*

## Structure

`OrderTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Transactions` | [`List<Transaction>`](../../doc/models/containers/transaction.md) | Optional | A transfer of funds from one party to another.<br><br>Available types of transactions are:<br><br>- Payment<br>- Refund<br>- External | List<Transaction> getTransactions() | setTransactions(List<Transaction> transactions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.OrderTransactions;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.PaymentStatus;
import app.cellpoint.us.api.payments.models.PaymentTransaction;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import app.cellpoint.us.api.payments.models.containers.Transaction;
import java.io.IOException;
import java.util.Arrays;

OrderTransactions orderTransactions = new OrderTransactions.Builder()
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
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

