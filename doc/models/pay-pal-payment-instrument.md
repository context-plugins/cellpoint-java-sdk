
# Pay Pal Payment Instrument

Represents a PayPal account or payment instrument used for transactions.
This schema is specific to PayPal and does not imply wallet storage.

*This model accepts additional fields of type Object.*

## Structure

`PayPalPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. | PaymentMethod getMethod() | setMethod(PaymentMethod method) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PayPalPaymentInstrument;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import java.io.IOException;

PayPalPaymentInstrument payPalPaymentInstrument = new PayPalPaymentInstrument.Builder(
    PaymentMethod.PAYPAL
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

