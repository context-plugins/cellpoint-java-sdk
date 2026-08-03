
# Retry Refund Response

The response object that is returned when the refund is retried.

*This model accepts additional fields of type Object.*

## Structure

`RetryRefundResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Status` | [`RefundStatus`](../../doc/models/refund-status.md) | Required | Status of the refund. | RefundStatus getStatus() | setStatus(RefundStatus status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.RefundStatus;
import app.cellpoint.us.api.payments.models.RetryRefundResponse;
import java.io.IOException;

RetryRefundResponse retryRefundResponse = new RetryRefundResponse.Builder(
    RefundStatus.REFUNDED
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

