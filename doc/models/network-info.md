
# Network Info

Information about the users ip.

*This model accepts additional fields of type Object.*

## Structure

`NetworkInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IpAddress` | `String` | Optional | - | String getIpAddress() | setIpAddress(String ipAddress) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.NetworkInfo;
import java.io.IOException;

NetworkInfo networkInfo = new NetworkInfo.Builder()
    .ipAddress("192.168.1.101")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

