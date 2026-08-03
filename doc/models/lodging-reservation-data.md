
# Lodging Reservation Data

Lodging reservation data for the order.

*This model accepts additional fields of type Object.*

## Structure

`LodgingReservationData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BookingReference` | `String` | Required | Reference number for the booking.<br><br>MUST match a bookingReference in `IndustryData.LodgingData`.<br><br>**Constraints**: *Minimum Length*: `1` | String getBookingReference() | setBookingReference(String bookingReference) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.LodgingReservationData;
import java.io.IOException;

LodgingReservationData lodgingReservationData = new LodgingReservationData.Builder(
    "REF001"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

