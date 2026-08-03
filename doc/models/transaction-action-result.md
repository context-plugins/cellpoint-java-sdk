
# Transaction Action Result

Result of a single action performed in bulk.

*This model accepts additional fields of type Object.*

## Structure

`TransactionActionResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Action` | [`TransactionAction`](../../doc/models/transaction-action.md) | Required | Represents an action to be performed on a transaction within a bulk operation.<br>Used to specify operations such as cancellation, capture, refund, closing, reconciliation, or post-authorization fraud check.<br>Each action is applied to a specific transaction and order, with an associated amount.<br>The 'type' property determines the nature of the action:<br><br>- CANCEL: Cancel the transaction.<br>- CAPTURE: Capture funds for the transaction.<br>- REFUND: Refund the transaction.<br>- CLOSE: Close the transaction.<br>- RECONCILIATION: Reconcile the transaction.<br>- POST_AUTH_FRAUD_CHECK: Perform a fraud check after authorization. | TransactionAction getAction() | setAction(TransactionAction action) |
| `Status` | [`ActionResultStatus`](../../doc/models/action-result-status.md) | Required | Result of the action. | ActionResultStatus getStatus() | setStatus(ActionResultStatus status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ActionResultStatus;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.TransactionAction;
import app.cellpoint.us.api.payments.models.TransactionActionResult;
import app.cellpoint.us.api.payments.models.Type19;
import java.io.IOException;

TransactionActionResult transactionActionResult = new TransactionActionResult.Builder(
    new TransactionAction.Builder(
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
    .build(),
    ActionResultStatus.SUCCEEDED
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

