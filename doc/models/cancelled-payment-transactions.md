
# Cancelled Payment Transactions

List of cancelled payment transactions.

*This model accepts additional fields of type Object.*

## Structure

`CancelledPaymentTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CancelledPaymentTransactions` | [`List<PaymentTransaction>`](../../doc/models/payment-transaction.md) | Required | **Constraints**: *Minimum Items*: `1` | List<PaymentTransaction> getCancelledPaymentTransactions() | setCancelledPaymentTransactions(List<PaymentTransaction> cancelledPaymentTransactions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.AddressVerificationStatus;
import app.cellpoint.us.api.payments.models.CancelledPaymentTransactions;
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
import app.cellpoint.us.api.payments.models.SecurityCodeMatchStatus;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import java.io.IOException;
import java.util.Arrays;

CancelledPaymentTransactions cancelledPaymentTransactions = new CancelledPaymentTransactions.Builder(
    Arrays.asList(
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
                    .fundingType(FundingType.CREDIT)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new PostalAddress.Builder(
                        "123 Main Street",
                        "94107",
                        "US"
                    )
                    .streetAddress2("streetAddress26")
                    .officeBoxNumber("officeBoxNumber6")
                    .locality("San Francisco")
                    .region("CA")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Phone.Builder(
                        "5555555555",
                        "+1"
                    )
                    .isPhoneVerified(false)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        )
        .orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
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
        .createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .paymentProcessor(new PaymentProcessor.Builder(
                "name8"
            )
            .mid("mid8")
            .externalTransactionId("externalTransactionId8")
            .authorizationCode("authorizationCode4")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .authorizedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .capturedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .canceledAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
        .hasFailedOver(true)
        .authorizationGroupId("INSURANCE")
        .addressVerificationStatus(AddressVerificationStatus.MATCH)
        .securityCodeStatus(SecurityCodeMatchStatus.MATCH)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

