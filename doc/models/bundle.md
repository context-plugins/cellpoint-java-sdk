
# Bundle

Represents a collection of products and/or services sold as a single unit.

*This model accepts additional fields of type Object.*

## Structure

`Bundle`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type12`](../../doc/models/type-12.md) | Required | Discriminator used to identify the type of line item. | Type12 getType() | setType(Type12 type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `BundledItems` | [`List<BundledItem>`](../../doc/models/containers/bundled-item.md) | Required | Represents a line item that is part of a bundle.<br><br>**Constraints**: *Minimum Items*: `1` | List<BundledItem> getBundledItems() | setBundledItems(List<BundledItem> bundledItems) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Bundle;
import app.cellpoint.us.api.payments.models.BundledProduct;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type11;
import app.cellpoint.us.api.payments.models.Type12;
import app.cellpoint.us.api.payments.models.containers.BundledItem;
import java.io.IOException;
import java.util.Arrays;

Bundle bundle = new Bundle.Builder(
    Type12.BUNDLE,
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
    Arrays.asList(
        BundledItem.fromBundledProduct(
            new BundledProduct.Builder(
                Type11.PRODUCT,
                "title2",
                "sku2",
                152,
                new NonNegativeAmount.Builder(
                    "currency6",
                    100L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                null
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        BundledItem.fromBundledProduct(
            new BundledProduct.Builder(
                Type11.PRODUCT,
                "title2",
                "sku2",
                152,
                new NonNegativeAmount.Builder(
                    "currency6",
                    100L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                new NonNegativeAmount.Builder(
                    null,
                    0L
                )
                .build()
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ),
        BundledItem.fromBundledProduct(
            new BundledProduct.Builder(
                Type11.PRODUCT,
                "title2",
                "sku2",
                152,
                new NonNegativeAmount.Builder(
                    "currency6",
                    100L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                new NonNegativeAmount.Builder(
                    null,
                    0L
                )
                .build()
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
)
.authorizationGroupId("PACKAGE")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

