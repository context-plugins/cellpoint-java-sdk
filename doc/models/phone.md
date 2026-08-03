
# Phone

Telephone number.

*This model accepts additional fields of type Object.*

## Structure

`Phone`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PhoneNumber` | `String` | Required | **Constraints**: *Minimum Length*: `6`, *Maximum Length*: `13`, *Pattern*: `^\d{6,13}$` | String getPhoneNumber() | setPhoneNumber(String phoneNumber) |
| `IsPhoneVerified` | `Boolean` | Optional | - | Boolean getIsPhoneVerified() | setIsPhoneVerified(Boolean isPhoneVerified) |
| `PhoneCountryCode` | `String` | Required | The codes are defined by the ITU-T in standards E.123 and E.164.<br>The prefixes enable international direct dialing (IDD) and<br>are also referred to as international subscriber dialing (ISD) codes.<br>Country codes are a component of the international telephone numbering plan and<br>are necessary only when dialing a telephone number to establish a call to another country.<br>Country codes are dialed before the national telephone number.<br>By convention, international telephone numbers are represented by prefixing the country code with a plus sign (+).<br>Only a plus sign and digits should be used in this field, despite some country codes often are written in formats<br>with other characters, for instance use +1767 for Dominica and not +1-767, +1 767 or +1(767).<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `5`, *Pattern*: `^[+]\d{1,5}$` | String getPhoneCountryCode() | setPhoneCountryCode(String phoneCountryCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Phone;
import java.io.IOException;

Phone phone = new Phone.Builder(
    "1234567890",
    "+1767"
)
.isPhoneVerified(false)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

