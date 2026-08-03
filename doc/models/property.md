
# Property

Details of the property where the lodging is located

*This model accepts additional fields of type Object.*

## Structure

`Property`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | Name of the property | String getName() | setName(String name) |
| `Code` | `String` | Required | Code of the property | String getCode() | setCode(String code) |
| `Address` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | Address of the property | PostalAddress getAddress() | setAddress(PostalAddress address) |
| `Email` | `String` | Optional | Email of the property | String getEmail() | setEmail(String email) |
| `Phone` | [`Phone`](../../doc/models/phone.md) | Required | Phone number of the property | Phone getPhone() | setPhone(Phone phone) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.Property;
import java.io.IOException;

Property property = new Property.Builder(
    "Hilton San Francisco Union Square",
    "HSFUS",
    new PostalAddress.Builder(
        "1600 Amphitheatre Pkwy",
        "94043",
        "US"
    )
    .streetAddress2("Apt 200")
    .officeBoxNumber("P.O. Box 37")
    .locality("Mountain View")
    .region("CA")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Phone.Builder(
        "1234567890",
        "+1767"
    )
    .isPhoneVerified(false)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.email("email8")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

