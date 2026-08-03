
# Fingerprint

Information about the fingerprint.

*This model accepts additional fields of type Object.*

## Structure

`Fingerprint`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Service` | `String` | Required | - | String getService() | setService(String service) |
| `Fingerprint` | `String` | Required | - | String getFingerprint() | setFingerprint(String fingerprint) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Fingerprint;
import java.io.IOException;

Fingerprint fingerprint = new Fingerprint.Builder(
    "Accertify",
    "0TkowpyjRLZflZwi"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

