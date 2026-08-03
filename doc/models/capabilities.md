
# Capabilities

*This model accepts additional fields of type Object.*

## Structure

`Capabilities`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SupportsApplePay` | `Boolean` | Optional | The users browser supports applepay. | Boolean getSupportsApplePay() | setSupportsApplePay(Boolean supportsApplePay) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Capabilities;
import java.io.IOException;

Capabilities capabilities = new Capabilities.Builder()
    .supportsApplePay(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

