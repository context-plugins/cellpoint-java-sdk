
# Transaction Base

Transaction base properties.

*This model accepts additional fields of type Object.*

## Structure

`TransactionBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `OrderId` | `String` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `Type` | [`Type17`](../../doc/models/type-17.md) | Required | Discriminator used to identify the type of transaction. | Type17 getType() | setType(Type17 type) |
| `Failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. | TransactionFailure getFailure() | setFailure(TransactionFailure failure) |
| `CreatedAt` | `LocalDateTime` | Optional, Read-only | When the transaction was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `PaymentProcessor` | [`PaymentProcessor`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. | PaymentProcessor getPaymentProcessor() | setPaymentProcessor(PaymentProcessor paymentProcessor) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.TransactionBase;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import java.io.IOException;

TransactionBase transactionBase = new TransactionBase.Builder(
    "pay_s5raFzPCU3yqlVJiTcI7FN",
    Type17.PAYMENT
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
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

