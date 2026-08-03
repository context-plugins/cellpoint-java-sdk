
# Airline Fare

Represents an airline fare that is part of a bundle.

*This model accepts additional fields of type Object.*

## Structure

`AirlineFare`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type1`](../../doc/models/type-1.md) | Required | Discriminator used to identify the type of line item. | Type1 getType() | setType(Type1 type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `Pnr` | `String` | Required | Passenger Name Record.<br><br>MUST match a PNR in `IndustryData.AirlineData`. | String getPnr() | setPnr(String pnr) |
| `CarrierName` | `String` | Required | - | String getCarrierName() | setCarrierName(String carrierName) |
| `PassengerIds` | `List<String>` | Optional | **Constraints**: *Unique Items Required* | List<String> getPassengerIds() | setPassengerIds(List<String> passengerIds) |
| `FareBasisCodes` | `List<String>` | Required | **Constraints**: *Minimum Length*: `3`, *Maximum Length*: `8`, *Pattern*: `^[a-zA-Z0-9]{3,8}$` | List<String> getFareBasisCodes() | setFareBasisCodes(List<String> fareBasisCodes) |
| `ItineraryType` | [`ItineraryType`](../../doc/models/itinerary-type.md) | Required | Type of itinerary being booked for travel.<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>Only a single journey is being taken, with no return journey booked.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>Two journeys are being booked, one outbound and one inbound. Final inbound journey will be returning to where the traveler started.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>Multiple journeys are being booked at once between various cities.</td><br>  </tr><br></tbody><br></table><br> | ItineraryType getItineraryType() | setItineraryType(ItineraryType itineraryType) |
| `JourneySegment` | [`JourneySegment`](../../doc/models/journey-segment.md) | Optional | Segment of the journey.<br><br>Given an the following `ItineraryType`, here are the example JourneySegment to use:<br><br><table><br><thead><br>  <tr><br>    <th>Itinerary Type</th><br>    <th>Journey Segment</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>ONE_WAY</td><br>    <td>OUTBOUND</td><br>    <td>Single Journey</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>OUTBOUND</td><br>    <td>First Journey, leaving.</td><br>  </tr><br>  <tr><br>    <td>ROUND_TRIP</td><br>    <td>INBOUND</td><br>    <td>Second Journey, returning.</td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_1</td><br>    <td>First Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_2</td><br>    <td>Second Journey </td><br>  </tr><br>  <tr><br>    <td>MULTI_CITY</td><br>    <td>MULTI_CITY_3</td><br>    <td>Third Journey </td><br>  </tr><br></tbody><br></table><br> | JourneySegment getJourneySegment() | setJourneySegment(JourneySegment journeySegment) |
| `PassengerTypeCode` | `String` | Optional | Passenger type code (PTC). IATA PTC values are 3-letter alphabetical. Example: ADT, SRC, CNN, INS.<br><br>Commonly used codes include (but definitely not limited to):<br><br>- `ADT`: Adult<br>- `CNN`: Child<br>- `INF`: Infant without a seat<br>- `INS`: Infant with a seat<br>- `SRC`: Senior Citizen<br><br>However, several carriers use non-standard codes that can be up to 5 alphanumeric characters.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `6` | String getPassengerTypeCode() | setPassengerTypeCode(String passengerTypeCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AirlineFare;
import app.cellpoint.us.api.payments.models.ItineraryType;
import app.cellpoint.us.api.payments.models.JourneySegment;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type1;
import java.io.IOException;
import java.util.Arrays;

AirlineFare airlineFare = new AirlineFare.Builder(
    Type1.AIRLINE_FARE,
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
    "Example Airlines",
    Arrays.asList(
        "fareBasisCodes0",
        "fareBasisCodes1"
    ),
    ItineraryType.ONE_WAY
)
.authorizationGroupId("PACKAGE")
.passengerIds(Arrays.asList(
        "passengerIds1",
        "passengerIds2"
    ))
.journeySegment(JourneySegment.OUTBOUND)
.passengerTypeCode("ADT")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

