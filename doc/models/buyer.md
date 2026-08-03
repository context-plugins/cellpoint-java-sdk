
# Buyer

Buyer information.

*This model accepts additional fields of type Object.*

## Structure

`Buyer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | [`CompletePersonName`](../../doc/models/complete-person-name.md) | Optional | Full name of an individual. | CompletePersonName getName() | setName(CompletePersonName name) |
| `IsGuest` | `boolean` | Required | If the buyer is using a guest account. If `true`, then `account` should not be passed. `account` *must* be passed if this is `false`. | boolean getIsGuest() | setIsGuest(boolean isGuest) |
| `Account` | [`Account`](../../doc/models/account.md) | Optional | Account information for the buyer. | Account getAccount() | setAccount(Account account) |
| `MerchantCustomerId` | `String` | Required | Identifier of the customer in the merchant's system. | String getMerchantCustomerId() | setMerchantCustomerId(String merchantCustomerId) |
| `Locale` | `String` | Optional | Buyer's set locale.<br><br>A combined string using a combination of standards for a language description - the ISO 639-1 standard<br>and a locale description - the ISO 3166 standard, which together make up the BCP-47 standard.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `5`, *Pattern*: `^[A-Za-z]{2}(-[A-Za-z]{2})?$` | String getLocale() | setLocale(String locale) |
| `Country` | `String` | Optional | Country of residence set by Buyer.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Account;
import app.cellpoint.us.api.payments.models.AccountStatus;
import app.cellpoint.us.api.payments.models.AccountType;
import app.cellpoint.us.api.payments.models.Buyer;
import app.cellpoint.us.api.payments.models.CompletePersonName;
import app.cellpoint.us.api.payments.models.Gender;
import java.io.IOException;

Buyer buyer = new Buyer.Builder(
    false,
    "A012345678"
)
.name(new CompletePersonName.Builder(
        "givenName4",
        "familyName8"
    )
    .middleName("middleName8")
    .namePrefix("namePrefix2")
    .nameSuffix("nameSuffix0")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.account(new Account.Builder(
        "username0",
        "emailAddress0"
    )
    .accountType(AccountType.INDIVIDUAL)
    .accountStatus(AccountStatus.SUSPENDED)
    .accountLevel("accountLevel2")
    .dateOfBirth(DateTimeHelper.fromSimpleDate("2016-03-13"))
    .gender(Gender.OTHER)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.locale("en-GB")
.country("US")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

