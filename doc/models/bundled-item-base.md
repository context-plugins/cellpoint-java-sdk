
# Bundled Item Base

Bundled line item base.

*This model accepts additional fields of type Object.*

## Structure

`BundledItemBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `Type` | [`Type4`](../../doc/models/type-4.md) | Required | The type of line item<br><br><table><br>  <thead><br>    <tr><br>      <th>Line Item Type</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>ACTIVITY</td><br>      <td>Activities, such as tours, museum tickets, etc.</td><br>    </tr><br>    <tr><br>      <td>AIRLINE_ANCILLARY</td><br>      <td>Ancillary services offered by airlines, such as baggage fees, seat upgrades, etc.</td><br>    </tr><br>    <tr><br>      <td>AIRLINE_FARE</td><br>      <td>Fares for a flight.</td><br>    </tr><br>    <tr><br>      <td>AUTO_RENTAL</td><br>      <td>Auto rental</td><br>    </tr><br>    <tr><br>      <td>DISCOUNT</td><br>      <td>Discount</td><br>    </tr><br>    <tr><br>      <td>LODGING_RESERVATION</td><br>      <td>Bookings of a room at a hotel, hostel, etc.</td><br>    </tr><br>    <tr><br>      <td>PRODUCT</td><br>      <td>Product is a catch-all for any other line item type not listed here.</td><br>    </tr><br>  </tbody><br></table><br> | Type4 getType() | setType(Type4 type) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.BundledItemBase;
import app.cellpoint.us.api.payments.models.Type4;
import java.io.IOException;

BundledItemBase bundledItemBase = new BundledItemBase.Builder(
    "Hotel Reservation",
    Type4.PRODUCT
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

