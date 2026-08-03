
# Fulfilled Lodging Reservation

Fulfilled lodging reservation.

*This model accepts additional fields of type Object.*

## Structure

`FulfilledLodgingReservation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type10`](../../doc/models/type-10.md) | Required | Discriminator used to identify the type of line item. | Type10 getType() | setType(Type10 type) |
| `FulfillmentStatus` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. | FulfillmentStatus getFulfillmentStatus() | setFulfillmentStatus(FulfillmentStatus fulfillmentStatus) |
| `FulfilledPrice` | [`Amount`](../../doc/models/amount.md) | Optional | Conditional property that should be sent if `fulfillmentStatus` is `PARTIAL`.<br><br>`fulfilledPrice` must be less than or equal to original `price`. | Amount getFulfilledPrice() | setFulfilledPrice(Amount fulfilledPrice) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.FulfilledLodgingReservation;
import app.cellpoint.us.api.payments.models.FulfillmentStatus;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type10;
import java.io.IOException;

FulfilledLodgingReservation fulfilledLodgingReservation = new FulfilledLodgingReservation.Builder(
    Type10.LODGING_RESERVATION,
    FulfillmentStatus.PARTIAL,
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
    .build()
)
.fulfilledPrice(new Amount.Builder(
        "currency4",
        204L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.authorizationGroupId("PACKAGE")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

