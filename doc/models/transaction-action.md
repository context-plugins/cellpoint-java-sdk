
# Transaction Action

Represents an action to be performed on a transaction within a bulk operation.
Used to specify operations such as cancellation, capture, refund, closing, reconciliation, or post-authorization fraud check.
Each action is applied to a specific transaction and order, with an associated amount.
The 'type' property determines the nature of the action:

- CANCEL: Cancel the transaction.
- CAPTURE: Capture funds for the transaction.
- REFUND: Refund the transaction.
- CLOSE: Close the transaction.
- RECONCILIATION: Reconcile the transaction.
- POST_AUTH_FRAUD_CHECK: Perform a fraud check after authorization.

*This model accepts additional fields of type Object.*

## Structure

`TransactionAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TransactionId` | `String` | Required | - | String getTransactionId() | setTransactionId(String transactionId) |
| `OrderId` | `String` | Required | - | String getOrderId() | setOrderId(String orderId) |
| `Amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getAmount() | setAmount(NonNegativeAmount amount) |
| `Type` | [`Type19`](../../doc/models/type-19.md) | Required | - | Type19 getType() | setType(Type19 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.TransactionAction;
import app.cellpoint.us.api.payments.models.Type19;
import java.io.IOException;

TransactionAction transactionAction = new TransactionAction.Builder(
    "123456",
    "123456",
    new NonNegativeAmount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Type19.CANCEL
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

