
# Airline Ancillary

Represents an airline ancillary that is part of a bundle.

*This model accepts additional fields of type Object.*

## Structure

`AirlineAncillary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type2`](../../doc/models/type-2.md) | Required | Discriminator used to identify the type of line item. | Type2 getType() | setType(Type2 type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `Pnr` | `String` | Required | Passenger Name Record.<br><br>MUST match a PNR in `IndustryData.AirlineData`. | String getPnr() | setPnr(String pnr) |
| `PassengerId` | `String` | Optional | If ancillary is linked to a specific passenger, include id linking it to that passenger. | String getPassengerId() | setPassengerId(String passengerId) |
| `JourneySegment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Optional | Optional journey segment that ancillary is tied to.<br><br>Example:<br>If a bag is being sold for an entire journey segment, regardless of number of layovers (legs), this should be provided. | JourneySegment getJourneySegment() | setJourneySegment(JourneySegment journeySegment) |
| `TravelLegId` | `String` | Optional | If ancillary is linked to a specific leg of travel, include id linking it to that leg. | String getTravelLegId() | setTravelLegId(String travelLegId) |
| `Details` | [`AncillaryDetails`](../../doc/models/ancillary-details.md) | Required | Airline Ancillary details and codes. | AncillaryDetails getDetails() | setDetails(AncillaryDetails details) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AirlineAncillary;
import app.cellpoint.us.api.payments.models.AncillaryDetails;
import app.cellpoint.us.api.payments.models.JourneySegment;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type2;
import java.io.IOException;
import java.util.LinkedHashMap;

AirlineAncillary airlineAncillary = new AirlineAncillary.Builder(
    Type2.AIRLINE_ANCILLARY,
    "Flight & Hotel Package",
    "SKU-001",
    1,
    new NonNegativeAmount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new NonNegativeAmount.Builder(
        "USD",
        10000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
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
.authorizationGroupId("PACKAGE")
.passengerId("7d71c9eb-723f-4f30-8da8-54374bd01b00")
.journeySegment(JourneySegment.MULTI_CITY_1)
.travelLegId("ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

