
# Airline Ancillary Data

Airline specific data

*This model accepts additional fields of type Object.*

## Structure

`AirlineAncillaryData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Pnr` | `String` | Required | Passenger Name Record.<br><br>MUST match a PNR in `IndustryData.AirlineData`. | String getPnr() | setPnr(String pnr) |
| `PassengerId` | `String` | Optional | If ancillary is linked to a specific passenger, include id linking it to that passenger. | String getPassengerId() | setPassengerId(String passengerId) |
| `JourneySegment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Optional | Optional journey segment that ancillary is tied to.<br><br>Example:<br>If a bag is being sold for an entire journey segment, regardless of number of layovers (legs), this should be provided. | JourneySegment getJourneySegment() | setJourneySegment(JourneySegment journeySegment) |
| `TravelLegId` | `String` | Optional | If ancillary is linked to a specific leg of travel, include id linking it to that leg. | String getTravelLegId() | setTravelLegId(String travelLegId) |
| `Details` | [`AncillaryDetails`](../../doc/models/ancillary-details.md) | Required | Airline Ancillary details and codes. | AncillaryDetails getDetails() | setDetails(AncillaryDetails details) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AirlineAncillaryData;
import app.cellpoint.us.api.payments.models.AncillaryDetails;
import app.cellpoint.us.api.payments.models.JourneySegment;
import java.io.IOException;
import java.util.LinkedHashMap;

AirlineAncillaryData airlineAncillaryData = new AirlineAncillaryData.Builder(
    "PNR001",
    new AncillaryDetails.Builder(
        "0MJ",
        "BG",
        "CY"
    )
    .rficCode("A")
    .descriptions(new LinkedHashMap<String, String>() {{
            put("10", "Up to 22 lb/10 kg");
            put("80", "Between 80 li/201 lcm and 109 li/277 lcm");
        }})
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.passengerId("7d71c9eb-723f-4f30-8da8-54374bd01b00")
.journeySegment(JourneySegment.MULTI_CITY_6)
.travelLegId("ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

