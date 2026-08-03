
# Airline Industry Data

AirlineIndustryData for the order.

*This model accepts additional fields of type Object.*

## Structure

`AirlineIndustryData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Pnr` | `String` | Required | - | String getPnr() | setPnr(String pnr) |
| `ItineraryType` | [`ItineraryType`](../../doc/models/itinerary-type.md) | Required | Type of itinerary being booked for travel.<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>Only a single journey is being taken, with no return journey booked.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>Two journeys are being booked, one outbound and one inbound. Final inbound journey will be returning to where the traveler started.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>Multiple journeys are being booked at once between various cities.</td><br>  </tr><br></tbody><br></table><br> | ItineraryType getItineraryType() | setItineraryType(ItineraryType itineraryType) |
| `Passengers` | [`List<Passenger>`](../../doc/models/passenger.md) | Required | Passengers that are traveling as part of this itinerary.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<Passenger> getPassengers() | setPassengers(List<Passenger> passengers) |
| `Itinerary` | [`List<TravelJourney>`](../../doc/models/travel-journey.md) | Required | A collection of Journeys that Passengers have booked.<br><br>#### Journey<br><br>Traveling from an origin to a destination. May have multiple Travel Legs as part of a journey to get to the final destination.<br><br>> Note that during a One-Way itinerary, there will be exactly 1 journey.<br>> <br>> On a Round-Trip itinerary, there will be exactly 2 journeys.<br>> <br>> Multi-City may have between 2+ journeys.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<TravelJourney> getItinerary() | setItinerary(List<TravelJourney> itinerary) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.AirlineIndustryData;
import app.cellpoint.us.api.payments.models.Airport;
import app.cellpoint.us.api.payments.models.Carrier;
import app.cellpoint.us.api.payments.models.Codeshare;
import app.cellpoint.us.api.payments.models.Gender;
import app.cellpoint.us.api.payments.models.ItineraryType;
import app.cellpoint.us.api.payments.models.JourneySegment;
import app.cellpoint.us.api.payments.models.Passenger;
import app.cellpoint.us.api.payments.models.TravelJourney;
import app.cellpoint.us.api.payments.models.TravelLeg;
import java.io.IOException;
import java.util.Arrays;

AirlineIndustryData airlineIndustryData = new AirlineIndustryData.Builder(
    "PNR001",
    ItineraryType.ONE_WAY,
    Arrays.asList(
        new Passenger.Builder(
            "John",
            "Smith",
            "7d71c9eb-723f-4f30-8da8-54374bd01b00",
            "ADT"
        )
        .middleName("Francis")
        .namePrefix("Mr.")
        .nameSuffix("IV")
        .dateOfBirth(DateTimeHelper.fromSimpleDate("1970-01-01"))
        .gender(Gender.FEMALE)
        .email("john.smith@example.com")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    Arrays.asList(
        new TravelJourney.Builder(
            JourneySegment.OUTBOUND,
            Arrays.asList(
                new TravelLeg.Builder(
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
                .build()
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

