
# Activity Data

Activity that is being purchased, such as tickets to an event.

*This model accepts additional fields of type Object.*

## Structure

`ActivityData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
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
import app.cellpoint.us.api.payments.models.ActivityData;
import app.cellpoint.us.api.payments.models.Location;
import java.io.IOException;

ActivityData activityData = new ActivityData.Builder(
    DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00")
)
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

