
# Travel Journey

Traveling from an origin to a destination. May have multiple Travel Legs as part of a journey to get to the final destination.

Note that during a One-Way itinerary, there will be exactly 1 journey.

On a Round-Trip itinerary, there will be exactly 2 journeys.

Multi-City may have between 2+ journeys.

*This model accepts additional fields of type Object.*

## Structure

`TravelJourney`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `JourneySegment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Required | Segment of the journey.<br><br>Given an the following `ItineraryType`, here are the example JourneySegment to use:<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Journey Segment</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>OUTBOUND</td><br>    <td>Single Journey</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>OUTBOUND</td><br>    <td>First Journey, leaving.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>INBOUND</td><br>    <td>Second Journey, returning.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_1</td><br>    <td>First Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_2</td><br>    <td>Second Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_3</td><br>    <td>Third Journey </td><br>  </tr><br></tbody><br></table><br> | JourneySegment getJourneySegment() | setJourneySegment(JourneySegment journeySegment) |
| `Legs` | [`List<TravelLeg>`](../../doc/models/travel-leg.md) | Required | A collection of travel legs that make up the journey.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<TravelLeg> getLegs() | setLegs(List<TravelLeg> legs) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Airport;
import app.cellpoint.us.api.payments.models.Carrier;
import app.cellpoint.us.api.payments.models.Codeshare;
import app.cellpoint.us.api.payments.models.JourneySegment;
import app.cellpoint.us.api.payments.models.TravelJourney;
import app.cellpoint.us.api.payments.models.TravelLeg;
import java.io.IOException;
import java.util.Arrays;

TravelJourney travelJourney = new TravelJourney.Builder(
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
.build();
```

