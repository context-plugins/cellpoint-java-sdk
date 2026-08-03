
# External Transaction

An External Transaction is one that is not processed by CellPoint,
but by an external third-party.

CellPoint takes no part in this transaction and is not responsible for the state.

This type of transaction is purely created as an indicator to our system and in our
reporting applications, that a transaction has happened externally.

For the purposes of checking if an order is fully paid for, we will count external
transactions towards the completion.

*This model accepts additional fields of type Object.*

## Structure

`ExternalTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `OrderId` | `String` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `Type` | [`Type17`](../../doc/models/type-17.md) | Required | Discriminator used to identify the type of transaction. | Type17 getType() | setType(Type17 type) |
| `Failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. | TransactionFailure getFailure() | setFailure(TransactionFailure failure) |
| `CreatedAt` | `LocalDateTime` | Optional, Read-only | When the transaction was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `PaymentProcessor` | [`PaymentProcessor`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. | PaymentProcessor getPaymentProcessor() | setPaymentProcessor(PaymentProcessor paymentProcessor) |
| `Supplier` | `String` | Required | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `100` | String getSupplier() | setSupplier(String supplier) |
| `ExternalType` | [`ExternalType`](../../doc/models/external-type.md) | Required | - | ExternalType getExternalType() | setExternalType(ExternalType externalType) |
| `Amount` | [`Amount`](../../doc/models/amount.md) | Required | The amount an item costs. | Amount getAmount() | setAmount(Amount amount) |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/containers/payment-instrument.md) | Required | The payment instrument that is being used in the transaction. | PaymentInstrument getPaymentInstrument() | setPaymentInstrument(PaymentInstrument paymentInstrument) |
| `AuthorizationGroupId` | `String` | Optional | Authorization group ID that this transaction belongs to. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.ExternalTransaction;
import app.cellpoint.us.api.payments.models.ExternalType;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import java.io.IOException;

ExternalTransaction externalTransaction = new ExternalTransaction.Builder(
    "pay_s5raFzPCU3yqlVJiTcI7FN",
    Type17.PAYMENT,
    "AIG",
    ExternalType.PROXY,
    new Amount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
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
.authorizationGroupId("INSURANCE")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

