
# Payment Transaction Processing Fee

If there is a fee for using the payment method (i.e. $5 fee for using ACH), that should be included here.

*This model accepts additional fields of type Object.*

## Structure

`PaymentTransactionProcessingFee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Currency` | `String` | Required | ISO 4217 currency code. Must be UPPERCASE.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3`, *Pattern*: `^[A-Z]{3}$` | String getCurrency() | setCurrency(String currency) |
| `Value` | `long` | Required | Cost in the lowest denominator of the currency.<br><br>E.g. 101 for £1.01<br><br>**Constraints**: `>= 0` | long getValue() | setValue(long value) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentTransactionProcessingFee;
import java.io.IOException;

PaymentTransactionProcessingFee paymentTransactionProcessingFee = new PaymentTransactionProcessingFee.Builder(
    "USD",
    101L
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

