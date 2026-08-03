
# Owner

*This model accepts additional fields of type Object.*

## Structure

`Owner`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional | **Constraints**: *Maximum Length*: `50` | String getId() | setId(String id) |
| `LoyaltyAccountId` | `String` | Optional | **Constraints**: *Maximum Length*: `100` | String getLoyaltyAccountId() | setLoyaltyAccountId(String loyaltyAccountId) |
| `GivenName` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. | String getGivenName() | setGivenName(String givenName) |
| `FamilyName` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. | String getFamilyName() | setFamilyName(String familyName) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Owner;
import java.io.IOException;

Owner owner = new Owner.Builder(
    "John",
    "Smith"
)
.id("6B29FC40-CA47-1067-B31D-00DD010662DA")
.loyaltyAccountId("abc12345")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

