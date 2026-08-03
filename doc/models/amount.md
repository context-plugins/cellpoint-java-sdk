
# Amount

The amount an item costs.

*This model accepts additional fields of type Object.*

## Structure

`Amount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | ISO 4217 currency code. Must be UPPERCASE.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3`, *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Value` | `long` | Required | Cost in the lowest denominator of the currency.<br><br>E.g. 101 for £1.01 | long getValue() | setValue(long value) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import java.io.IOException;

Amount amount = new Amount.Builder(
    "USD",
    101L
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

