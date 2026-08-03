
# Action Completion Response

The response object that is returned when the action is completed.

*This model accepts additional fields of type Object.*

## Structure

`ActionCompletionResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Transaction` | [`PaymentTransaction`](../../doc/models/payment-transaction.md) | Optional | A Payment Transaction is a transaction that is processed by a payment processor. | PaymentTransaction getTransaction() | setTransaction(PaymentTransaction transaction) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.ActionCompletionResponse;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.PaymentStatus;
import app.cellpoint.us.api.payments.models.PaymentTransaction;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import java.io.IOException;

ActionCompletionResponse actionCompletionResponse = new ActionCompletionResponse.Builder()
    .transaction(new PaymentTransaction.Builder(
        "id8",
        Type17.EXTERNAL,
        PaymentStatus.CANCELLATION_INITIATED,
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
    .orderId("orderId6")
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
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

