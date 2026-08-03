
# Account

Account information for the buyer.

*This model accepts additional fields of type Object.*

## Structure

`Account`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Username` | `String` | Required | Username of the buyer. | String getUsername() | setUsername(String username) |
| `EmailAddress` | `String` | Required | User email address | String getEmailAddress() | setEmailAddress(String emailAddress) |
| `AccountType` | [`AccountType`](../../doc/models/account-type.md) | Optional | - | AccountType getAccountType() | setAccountType(AccountType accountType) |
| `AccountStatus` | [`AccountStatus`](../../doc/models/account-status.md) | Optional | **Default**: `AccountStatus.ACTIVE` | AccountStatus getAccountStatus() | setAccountStatus(AccountStatus accountStatus) |
| `AccountLevel` | `String` | Optional | Merchant defined level of the account. | String getAccountLevel() | setAccountLevel(String accountLevel) |
| `DateOfBirth` | `LocalDate` | Optional | The shopper's date of birth.<br><br>Format ISO-8601: YYYY-MM-DD | LocalDate getDateOfBirth() | setDateOfBirth(LocalDate dateOfBirth) |
| `Gender` | [`Gender`](../../doc/models/gender.md) | Optional | Genders for individuals | Gender getGender() | setGender(Gender gender) |
| `History` | [`BuyerHistory`](../../doc/models/buyer-history.md) | Optional | Buyer's account history, used for fraud checks. | BuyerHistory getHistory() | setHistory(BuyerHistory history) |
| `IsMobileAppInstalled` | `Boolean` | Optional | If buyer has installed the merchant's mobile app. | Boolean getIsMobileAppInstalled() | setIsMobileAppInstalled(Boolean isMobileAppInstalled) |
| `LoyaltyAccount` | [`LoyaltyAccount`](../../doc/models/loyalty-account.md) | Optional | Loyalty account information. | LoyaltyAccount getLoyaltyAccount() | setLoyaltyAccount(LoyaltyAccount loyaltyAccount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Account;
import app.cellpoint.us.api.payments.models.AccountStatus;
import app.cellpoint.us.api.payments.models.AccountType;
import app.cellpoint.us.api.payments.models.Gender;
import java.io.IOException;

Account account = new Account.Builder(
    "johnsmith001",
    "john.smith@example.com"
)
.accountType(AccountType.INDIVIDUAL)
.accountStatus(AccountStatus.ACTIVE)
.accountLevel("GOLD")
.dateOfBirth(DateTimeHelper.fromSimpleDate("1970-01-01"))
.gender(Gender.FEMALE)
.isMobileAppInstalled(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

