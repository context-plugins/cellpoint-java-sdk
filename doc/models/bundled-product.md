
# Bundled Product

Represents a product that is part of a bundle.

*This model accepts additional fields of type Object.*

## Structure

`BundledProduct`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type11`](../../doc/models/type-11.md) | Required | Discriminator used to identify the type of line item. | Type11 getType() | setType(Type11 type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.BundledProduct;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type11;
import java.io.IOException;

BundledProduct bundledProduct = new BundledProduct.Builder(
    Type11.PRODUCT,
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
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

