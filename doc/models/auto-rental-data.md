
# Auto Rental Data

Auto rental data for the order.

*This model accepts additional fields of type Object.*

## Structure

`AutoRentalData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BookingReference` | `String` | Required | The booking reference number for the rental.<br><br>MUST match a bookingReference in `IndustryData.AutoRentalData`<br><br>**Constraints**: *Minimum Length*: `1` | String getBookingReference() | setBookingReference(String bookingReference) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AutoRentalData;
import java.io.IOException;

AutoRentalData autoRentalData = new AutoRentalData.Builder(
    "REF001"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

