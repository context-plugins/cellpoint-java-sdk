
# Payment Instrument Base

The payment instrument that is being used in the transaction.

*This model accepts additional fields of type Object.*

## Structure

`PaymentInstrumentBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. | PaymentMethod getMethod() | setMethod(PaymentMethod method) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentInstrumentBase;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import java.io.IOException;

PaymentInstrumentBase paymentInstrumentBase = new PaymentInstrumentBase.Builder(
    PaymentMethod.CARD
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

