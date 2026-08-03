
# Security Code

Configuration related to card security codes (e.g. CVVs).

*This model accepts additional fields of type Object.*

## Structure

`SecurityCode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Digits` | `int` | Required | Exact number of digts that the security code should be.<br><br>**Constraints**: `>= 0`, `<= 4` | int getDigits() | setDigits(int digits) |
| `Required` | `boolean` | Required | If the card's security code is required.<br><br>Some card schemes, like UATP do not use security codes. | boolean getRequired() | setRequired(boolean required) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.SecurityCode;
import java.io.IOException;

SecurityCode securityCode = new SecurityCode.Builder(
    3,
    true
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

