
# Payments V1 Refunds Closures Request

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1RefundsClosuresRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Note` | `String` | Optional | Optional note to attach to the refund closure. | String getNote() | setNote(String note) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentsV1RefundsClosuresRequest;
import java.io.IOException;

PaymentsV1RefundsClosuresRequest paymentsV1RefundsClosuresRequest = new PaymentsV1RefundsClosuresRequest.Builder()
    .note("Closing the refund")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

