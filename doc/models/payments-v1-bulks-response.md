
# Payments V1 Bulks Response

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1BulksResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | Identifier of the triggered bulk.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^blk_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentsV1BulksResponse;
import java.io.IOException;

PaymentsV1BulksResponse paymentsV1BulksResponse = new PaymentsV1BulksResponse.Builder()
    .id("blk_s5raFzPCU3yqlVJiTcI7FN")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

