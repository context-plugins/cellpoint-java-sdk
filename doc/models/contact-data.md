
# Contact Data

Contains contact data for the cardholder.

*This model accepts additional fields of type Object.*

## Structure

`ContactData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BillingAddress` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. | PostalAddress getBillingAddress() | setBillingAddress(PostalAddress billingAddress) |
| `Phone` | [`Phone`](../../doc/models/phone.md) | Required | Telephone number. | Phone getPhone() | setPhone(Phone phone) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ContactData;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import java.io.IOException;

ContactData contactData = new ContactData.Builder(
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
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

