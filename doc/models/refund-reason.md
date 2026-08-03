
# Refund Reason

Optional merchant-defined reason for the refund.

*This model accepts additional fields of type Object.*

## Structure

`RefundReason`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Code` | `String` | Required | Merchant-defined code for the reason of the refund.<br><br>**Constraints**: *Maximum Length*: `50` | String getCode() | setCode(String code) |
| `Description` | `String` | Required | Human-readable reason for the refund.<br><br>**Constraints**: *Maximum Length*: `10000` | String getDescription() | setDescription(String description) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.RefundReason;
import java.io.IOException;

RefundReason refundReason = new RefundReason.Builder(
    "XY",
    "Service unfulfilled."
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

