
# Failover

*This model accepts additional fields of type Object.*

## Structure

`Failover`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ProcessorName` | `String` | Optional | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` | String getProcessorName() | setProcessorName(String processorName) |
| `Mid` | `String` | Optional | Merchant Id (MID) used with the payment processor. | String getMid() | setMid(String mid) |
| `Failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. | TransactionFailure getFailure() | setFailure(TransactionFailure failure) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Failover;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import java.io.IOException;

Failover failover = new Failover.Builder()
    .processorName("Chase")
    .mid("MERCHANT-ID-123")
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
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

