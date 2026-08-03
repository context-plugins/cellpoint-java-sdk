
# Payments V1 Orders Payments Retry Failed Refunds Request

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1OrdersPaymentsRetryFailedRefundsRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Note` | `String` | Optional | Optional note to attach to the refund retry. | String getNote() | setNote(String note) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentsV1OrdersPaymentsRetryFailedRefundsRequest;
import java.io.IOException;

PaymentsV1OrdersPaymentsRetryFailedRefundsRequest paymentsV1OrdersPaymentsRetryFailedRefundsRequest = new PaymentsV1OrdersPaymentsRetryFailedRefundsRequest.Builder()
    .note("Retrying refund due to previous failure")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

