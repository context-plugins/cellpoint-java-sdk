
# Passenger

Passenger that is traveling.

*This model accepts additional fields of type Object.*

## Structure

`Passenger`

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
| `Id` | `String` | Required | Identifier for passenger that is unique within this order.<br>This identifier should be used for any reference to this passenger elsewhere,<br>such as fares or ancillaries in the price summary.<br><br>How this identifier is generated is up to the merchant, as long as it is unique within the order. | String getId() | setId(String id) |
| `Type` | `String` | Required | Passenger type code (PTC). IATA PTC values are 3-letter alphabetical. Example: ADT, SRC, CNN, INS.<br><br>Commonly used codes include (but definitely not limited to):<br><br>- `ADT`: Adult<br>- `CNN`: Child<br>- `INF`: Infant without a seat<br>- `INS`: Infant with a seat<br>- `SRC`: Senior Citizen<br><br>However, several carriers use non-standard codes that can be up to 5 alphanumeric characters.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `6` | String getType() | setType(String type) |
| `Documents` | [`List<IdentifyingDocument>`](../../doc/models/identifying-document.md) | Optional | **Constraints**: *Unique Items Required* | List<IdentifyingDocument> getDocuments() | setDocuments(List<IdentifyingDocument> documents) |
| `LoyaltyAccount` | [`LoyaltyAccount`](../../doc/models/loyalty-account.md) | Optional | Loyalty account information. | LoyaltyAccount getLoyaltyAccount() | setLoyaltyAccount(LoyaltyAccount loyaltyAccount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Gender;
import app.cellpoint.us.api.payments.models.Passenger;
import java.io.IOException;

Passenger passenger = new Passenger.Builder(
    "John",
    "Smith",
    "7d71c9eb-723f-4f30-8da8-54374bd01b00",
    "ADT"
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

