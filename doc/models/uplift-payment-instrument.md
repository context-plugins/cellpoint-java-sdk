
# Uplift Payment Instrument

The Uplift payment instrument used in the transaction.

*This model accepts additional fields of type Object.*

## Structure

`UpliftPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`Method`](../../doc/models/method.md) | Required | Discriminator for Uplift payment instrument. | Method getMethod() | setMethod(Method method) |
| `UpId` | `String` | Required | Merchant's Uplift client ID | String getUpId() | setUpId(String upId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Method;
import app.cellpoint.us.api.payments.models.UpliftPaymentInstrument;
import java.io.IOException;

UpliftPaymentInstrument upliftPaymentInstrument = new UpliftPaymentInstrument.Builder(
    Method.UPLIFT,
    "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

