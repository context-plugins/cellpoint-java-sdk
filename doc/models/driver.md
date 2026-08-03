
# Driver

Person who is put down as a driver for an auto rental.

*This model accepts additional fields of type Object.*

## Structure

`Driver`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GivenName` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. | String getGivenName() | setGivenName(String givenName) |
| `FamilyName` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. | String getFamilyName() | setFamilyName(String familyName) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Driver;
import java.io.IOException;

Driver driver = new Driver.Builder(
    "John",
    "Smith"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

