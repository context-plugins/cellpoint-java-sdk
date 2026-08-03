
# Uplift Config

Configuration for Uplift.

*This model accepts additional fields of type Object.*

## Structure

`UpliftConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `UpId` | `String` | Required | Merchant's Uplift client ID | String getUpId() | setUpId(String upId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.UpliftConfig;
import java.io.IOException;

UpliftConfig upliftConfig = new UpliftConfig.Builder(
    "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

