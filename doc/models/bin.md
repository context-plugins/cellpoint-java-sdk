
# Bin

The first digits of a card number, which identify the card issuer.

*This model accepts additional fields of type Object.*

## Structure

`Bin`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Bin` | `String` | Required | The first digits of a card number, which identify the card issuer. 4 digits minimum.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `11`, *Pattern*: `^\d{4,11}$` | String getBin() | setBin(String bin) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Bin;
import java.io.IOException;

Bin bin = new Bin.Builder(
    "123456"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

