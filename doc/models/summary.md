
# Summary

Summary of the results of the bulk payment.

*This model accepts additional fields of type Object.*

## Structure

`Summary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Results` | [`List<TransactionActionResult>`](../../doc/models/transaction-action-result.md) | Required | - | List<TransactionActionResult> getResults() | setResults(List<TransactionActionResult> results) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ActionResultStatus;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Summary;
import app.cellpoint.us.api.payments.models.TransactionAction;
import app.cellpoint.us.api.payments.models.TransactionActionResult;
import app.cellpoint.us.api.payments.models.Type19;
import java.io.IOException;
import java.util.Arrays;

Summary summary = new Summary.Builder(
    Arrays.asList(
        new TransactionActionResult.Builder(
            new TransactionAction.Builder(
                "txn_abc123",
                "ord_def456",
                new NonNegativeAmount.Builder(
                    "USD",
                    10000L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                Type19.CAPTURE
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            ActionResultStatus.SUCCEEDED
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new TransactionActionResult.Builder(
            new TransactionAction.Builder(
                "txn_ghi789",
                "ord_jkl012",
                new NonNegativeAmount.Builder(
                    "USD",
                    5000L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                Type19.REFUND
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            ActionResultStatus.PENDING
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

