
# Bundled Discount

Represents a discount that is part of a bundle.

*This model accepts additional fields of type Object.*

## Structure

`BundledDiscount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type9`](../../doc/models/type-9.md) | Required | Discriminator used to identify the type of line item. | Type9 getType() | setType(Type9 type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `DiscountCode` | `String` | Required | The code that has been applied as a promotion. | String getDiscountCode() | setDiscountCode(String discountCode) |
| `DiscountAmount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} | NonPositiveAmount getDiscountAmount() | setDiscountAmount(NonPositiveAmount discountAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.BundledDiscount;
import app.cellpoint.us.api.payments.models.NonPositiveAmount;
import app.cellpoint.us.api.payments.models.Type9;
import java.io.IOException;

BundledDiscount bundledDiscount = new BundledDiscount.Builder(
    Type9.DISCOUNT,
    "Hotel Reservation",
    "DISCOUNT100",
    new NonPositiveAmount.Builder(
        "USD",
        -101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

