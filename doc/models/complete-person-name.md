
# Complete Person Name

Full name of an individual.

*This model accepts additional fields of type Object.*

## Structure

`CompletePersonName`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GivenName` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. | String getGivenName() | setGivenName(String givenName) |
| `FamilyName` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. | String getFamilyName() | setFamilyName(String familyName) |
| `MiddleName` | `String` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. | String getMiddleName() | setMiddleName(String middleName) |
| `NamePrefix` | `String` | Optional | The portion of a name's full form of address that precedes the name itself. | String getNamePrefix() | setNamePrefix(String namePrefix) |
| `NameSuffix` | `String` | Optional | The portion of a name's full form of address that follows the name itself. | String getNameSuffix() | setNameSuffix(String nameSuffix) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CompletePersonName;
import java.io.IOException;

CompletePersonName completePersonName = new CompletePersonName.Builder(
    "John",
    "Smith"
)
.middleName("Francis")
.namePrefix("Mr.")
.nameSuffix("IV")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

