
# Travel Leg

Leg in the journey.

*This model accepts additional fields of type Object.*

## Structure

`TravelLeg`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Identifier for leg that is unique within this order.<br>This identifier should be used for any reference to this travel leg elsewhere,<br>such as linking this specific leg to an ancillary in the price summary.<br><br>How this identifier is generated is up to the merchant, as long as it is unique within the order. | String getId() | setId(String id) |
| `Origin` | [`Airport`](../../doc/models/airport.md) | Required | The travel airport details. | Airport getOrigin() | setOrigin(Airport origin) |
| `Destination` | [`Airport`](../../doc/models/airport.md) | Required | The travel airport details. | Airport getDestination() | setDestination(Airport destination) |
| `DepartureTime` | `LocalDateTime` | Required | The date and time of departure. | LocalDateTime getDepartureTime() | setDepartureTime(LocalDateTime departureTime) |
| `ArrivalTime` | `LocalDateTime` | Required | The date and time of arrival. | LocalDateTime getArrivalTime() | setArrivalTime(LocalDateTime arrivalTime) |
| `BookingClassCode` | `String` | Optional | IATA code for the class of service for this leg of the trip, such as coach or first class.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{1,2}$` | String getBookingClassCode() | setBookingClassCode(String bookingClassCode) |
| `ServiceLevel` | `String` | Optional | Service level purchased, i.e. Economy, Business, First. | String getServiceLevel() | setServiceLevel(String serviceLevel) |
| `Carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | Carrier of this flight.<br><br>> In case of codeshare, this is the marketing flight number. | Carrier getCarrier() | setCarrier(Carrier carrier) |
| `FlightNumber` | `String` | Optional | Number assigned to this individual flight.<br><br>> In case of codeshare, this is the marketing flight number.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `7`, *Pattern*: `^[a-zA-Z0-9]{1,7}$` | String getFlightNumber() | setFlightNumber(String flightNumber) |
| `Codeshare` | [`Codeshare`](../../doc/models/codeshare.md) | Optional | Information about codesharing agreement for this flight. | Codeshare getCodeshare() | setCodeshare(Codeshare codeshare) |
| `StopOverAllowed` | `Boolean` | Optional | - | Boolean getStopOverAllowed() | setStopOverAllowed(Boolean stopOverAllowed) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Airport;
import app.cellpoint.us.api.payments.models.Carrier;
import app.cellpoint.us.api.payments.models.Codeshare;
import app.cellpoint.us.api.payments.models.TravelLeg;
import java.io.IOException;

TravelLeg travelLeg = new TravelLeg.Builder(
    "ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00",
    new Airport.Builder(
        "US",
        "Atlanta Hartsfield-Jackson airport",
        "JFK"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Airport.Builder(
        "US",
        "Atlanta Hartsfield-Jackson airport",
        "JFK"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00"),
    DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00")
)
.bookingClassCode("H")
.serviceLevel("Economy")
.carrier(new Carrier.Builder(
        "code0",
        "name2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.flightNumber("BA98")
.codeshare(new Codeshare.Builder()
        .operatingCarrier(new Carrier.Builder(
            "code8",
            "name0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
        .operatingFlightNumber("operatingFlightNumber2")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.stopOverAllowed(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

