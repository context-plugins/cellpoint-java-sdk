
# Non Positive Amount

An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…}

*This model accepts additional fields of type Object.*

## Structure

`NonPositiveAmount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | ISO 4217 currency code. Must be UPPERCASE.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3`, *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Value` | `long` | Required | Cost in the lowest denominator of the currency.<br><br>E.g. -101 for -£1.01<br><br>**Constraints**: `<= 0` | long getValue() | setValue(long value) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.NonPositiveAmount;
import java.io.IOException;

NonPositiveAmount nonPositiveAmount = new NonPositiveAmount.Builder(
    "USD",
    -101L
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

