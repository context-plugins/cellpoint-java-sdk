
# Trigger Bulk Request

Request object for triggering bulk payments.

*This model accepts additional fields of type Object.*

## Structure

`TriggerBulkRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BulkActions` | [`List<TransactionAction>`](../../doc/models/transaction-action.md) | Required | List of actions to be performed in bulk. | List<TransactionAction> getBulkActions() | setBulkActions(List<TransactionAction> bulkActions) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.TransactionAction;
import app.cellpoint.us.api.payments.models.TriggerBulkRequest;
import app.cellpoint.us.api.payments.models.Type19;
import java.io.IOException;
import java.util.Arrays;

TriggerBulkRequest triggerBulkRequest = new TriggerBulkRequest.Builder(
    Arrays.asList(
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
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

