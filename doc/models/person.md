
# Person

Person information.

*This model accepts additional fields of type Object.*

## Structure

`Person`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GivenName` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. | String getGivenName() | setGivenName(String givenName) |
| `FamilyName` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. | String getFamilyName() | setFamilyName(String familyName) |
| `MiddleName` | `String` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. | String getMiddleName() | setMiddleName(String middleName) |
| `NamePrefix` | `String` | Optional | The portion of a name's full form of address that precedes the name itself. | String getNamePrefix() | setNamePrefix(String namePrefix) |
| `NameSuffix` | `String` | Optional | The portion of a name's full form of address that follows the name itself. | String getNameSuffix() | setNameSuffix(String nameSuffix) |
| `DateOfBirth` | `LocalDate` | Optional | The shopper's date of birth.<br><br>Format ISO-8601: YYYY-MM-DD | LocalDate getDateOfBirth() | setDateOfBirth(LocalDate dateOfBirth) |
| `Gender` | [`Gender`](../../doc/models/gender.md) | Optional | Genders for individuals | Gender getGender() | setGender(Gender gender) |
| `Email` | `String` | Optional | User email address | String getEmail() | setEmail(String email) |
| `Phone` | [`Phone`](../../doc/models/phone.md) | Optional | Telephone number. | Phone getPhone() | setPhone(Phone phone) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Gender;
import app.cellpoint.us.api.payments.models.Person;
import java.io.IOException;

Person person = new Person.Builder(
    "John",
    "Smith"
)
.middleName("Francis")
.namePrefix("Mr.")
.nameSuffix("IV")
.dateOfBirth(DateTimeHelper.fromSimpleDate("1970-01-01"))
.gender(Gender.FEMALE)
.email("john.smith@example.com")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

