
# Bundled Lodging Reservation

Represents a lodging reservation that is part of a bundle.

*This model accepts additional fields of type Object.*

## Structure

`BundledLodgingReservation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type10`](../../doc/models/type-10.md) | Required | Discriminator used to identify the type of line item. | Type10 getType() | setType(Type10 type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `BookingReference` | `String` | Required | Reference number for the booking.<br><br>MUST match a bookingReference in `IndustryData.LodgingData`.<br><br>**Constraints**: *Minimum Length*: `1` | String getBookingReference() | setBookingReference(String bookingReference) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.BundledLodgingReservation;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type10;
import java.io.IOException;

BundledLodgingReservation bundledLodgingReservation = new BundledLodgingReservation.Builder(
    Type10.LODGING_RESERVATION,
    "Hotel Reservation",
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
    "REF001"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

