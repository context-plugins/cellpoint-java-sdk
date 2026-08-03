
# Discount Data

Promotion code applied to the order.

*This model accepts additional fields of type Object.*

## Structure

`DiscountData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `DiscountCode` | `String` | Required | The code that has been applied as a promotion. | String getDiscountCode() | setDiscountCode(String discountCode) |
| `DiscountAmount` | [`NonPositiveAmount`](../../doc/models/non-positive-amount.md) | Required | An amount that is a nonpositive number, i.e. {0, -1, -2, -3, -4, -5,…} | NonPositiveAmount getDiscountAmount() | setDiscountAmount(NonPositiveAmount discountAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.DiscountData;
import app.cellpoint.us.api.payments.models.NonPositiveAmount;
import java.io.IOException;

DiscountData discountData = new DiscountData.Builder(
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

