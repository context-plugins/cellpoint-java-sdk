
# Activity

Represents an activity that is part of a bundle.

*This model accepts additional fields of type Object.*

## Structure

`Activity`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type`](../../doc/models/type.md) | Required | Discriminator used to identify the type of line item. | Type getType() | setType(Type type) |
| `Title` | `String` | Required | What should be shown as the title of the line item on a receipt or billing summary. | String getTitle() | setTitle(String title) |
| `AuthorizationGroupId` | `String` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `Sku` | `String` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` | String getSku() | setSku(String sku) |
| `Quantity` | `int` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` | int getQuantity() | setQuantity(int quantity) |
| `UnitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnitPrice() | setUnitPrice(NonNegativeAmount unitPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `Language` | `String` | Optional | Language (ISO 639-1) code of the language that the activity will be in.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[a-z]{2}$` | String getLanguage() | setLanguage(String language) |
| `ActivityType` | `String` | Optional | Type of activity.<br><br>Options are:<br><br>- comedy<br>- concert<br>- sports<br>- theater | String getActivityType() | setActivityType(String activityType) |
| `Location` | [`Location`](../../doc/models/location.md) | Optional | Details about a particular location. | Location getLocation() | setLocation(Location location) |
| `SupplierName` | `String` | Optional | Name of company supplying this activity. | String getSupplierName() | setSupplierName(String supplierName) |
| `StartTime` | `LocalDateTime` | Required | Planned start time of the activity. | LocalDateTime getStartTime() | setStartTime(LocalDateTime startTime) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Activity;
import app.cellpoint.us.api.payments.models.Location;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type;
import java.io.IOException;

Activity activity = new Activity.Builder(
    Type.ACTIVITY,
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
    DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00")
)
.authorizationGroupId("PACKAGE")
.language("en")
.activityType("Theater")
.location(new Location.Builder(
        "country8",
        "name4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.supplierName("ACME")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

