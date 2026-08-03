
# Fulfilled Discount

Fulfilled discount.

*This model accepts additional fields of type Object.*

## Structure

`FulfilledDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type9`](../../doc/models/type-9.md) | Required | Discriminator used to identify the type of line item. | Type9 getType() | setType(Type9 type) |
| `FulfillmentStatus` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. | FulfillmentStatus getFulfillmentStatus() | setFulfillmentStatus(FulfillmentStatus fulfillmentStatus) |
| `FulfilledPrice` | [`Amount`](../../doc/models/amount.md) | Optional | Conditional property that should be sent if `fulfillmentStatus` is `PARTIAL`.<br><br>`fulfilledPrice` must be less than or equal to original `price`. | Amount getFulfilledPrice() | setFulfilledPrice(Amount fulfilledPrice) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `DiscountCode` | `String` | Required | The code that has been applied as a promotion. | String getDiscountCode() | setDiscountCode(String discountCode) |
| `DiscountAmount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} | NonPositiveAmount getDiscountAmount() | setDiscountAmount(NonPositiveAmount discountAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.FulfilledDiscount;
import app.cellpoint.us.api.payments.models.FulfillmentStatus;
import app.cellpoint.us.api.payments.models.NonPositiveAmount;
import app.cellpoint.us.api.payments.models.Type9;
import java.io.IOException;

FulfilledDiscount fulfilledDiscount = new FulfilledDiscount.Builder(
    Type9.DISCOUNT,
    FulfillmentStatus.PARTIAL,
    "Flight & Hotel Package",
    "DISCOUNT100",
    new NonPositiveAmount.Builder(
        "USD",
        -101L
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

