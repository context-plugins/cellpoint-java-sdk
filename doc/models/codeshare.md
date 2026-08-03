
# Codeshare

Information about codesharing agreement for this flight.

*This model accepts additional fields of type Object.*

## Structure

`Codeshare`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OperatingCarrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | Details of the carrier for this leg of the trip. | Carrier getOperatingCarrier() | setOperatingCarrier(Carrier operatingCarrier) |
| `OperatingFlightNumber` | `String` | Optional | Number assigned to this individual flight<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `7`, *Pattern*: `^[a-zA-Z0-9]{1,7}$` | String getOperatingFlightNumber() | setOperatingFlightNumber(String operatingFlightNumber) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Carrier;
import app.cellpoint.us.api.payments.models.Codeshare;
import java.io.IOException;

Codeshare codeshare = new Codeshare.Builder()
    .operatingCarrier(new Carrier.Builder(
        "code8",
        "name0"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .operatingFlightNumber("BA98")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

