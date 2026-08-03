
# Line Item Base

Line item base. Represents the common fields shared across all
billable items on an order.

*This model accepts additional fields of type Object.*

## Structure

`LineItemBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `Type` | [`LineItemType`](../../doc/models/line-item-type.md) | Required | The type of line item. | LineItemType getType() | setType(LineItemType type) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.LineItemBase;
import app.cellpoint.us.api.payments.models.LineItemType;
import java.io.IOException;

LineItemBase lineItemBase = new LineItemBase.Builder(
    "Flight & Hotel Package",
    LineItemType.PRODUCT
)
.authorizationGroupId("PACKAGE")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

