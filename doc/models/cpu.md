
# Cpu

Get type of CPU architecture from user-agent string.

*This model accepts additional fields of type Object.*

## Structure

`Cpu`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Architecture` | `String` | Required | - | String getArchitecture() | setArchitecture(String architecture) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Cpu;
import java.io.IOException;

Cpu cpu = new Cpu.Builder(
    "ARM"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

