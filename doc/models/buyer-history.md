
# Buyer History

Buyer's account history, used for fraud checks.

*This model accepts additional fields of type Object.*

## Structure

`BuyerHistory`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CreatedAt` | `LocalDateTime` | Optional | Date and time of when the account was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `EmailModifedAt` | `LocalDateTime` | Optional | Date and time of when the email on the account was last updated. | LocalDateTime getEmailModifedAt() | setEmailModifedAt(LocalDateTime emailModifedAt) |
| `EmailVerifiedAt` | `LocalDateTime` | Optional | Date and time of when the email on the account was last verified. | LocalDateTime getEmailVerifiedAt() | setEmailVerifiedAt(LocalDateTime emailVerifiedAt) |
| `PasswordModifiedAt` | `LocalDateTime` | Optional | Date and time of when the password on the account was last updated. | LocalDateTime getPasswordModifiedAt() | setPasswordModifiedAt(LocalDateTime passwordModifiedAt) |
| `PasswordHistoryType` | [`PasswordChangeType`](../../doc/models/password-change-type.md) | Optional | If the buyer has changed their password before and if it was recent or historical. | PasswordChangeType getPasswordHistoryType() | setPasswordHistoryType(PasswordChangeType passwordHistoryType) |
| `PurchasesPastDay` | `Integer` | Optional | Number of purchases made in the past day by this account.<br><br>**Constraints**: `>= 0` | Integer getPurchasesPastDay() | setPurchasesPastDay(Integer purchasesPastDay) |
| `PurchasesPastYear` | `Integer` | Optional | Number of purchases made in the past year by this account.<br><br>**Constraints**: `>= 0` | Integer getPurchasesPastYear() | setPurchasesPastYear(Integer purchasesPastYear) |
| `PurchasesTotal` | `Integer` | Optional | Total number of purchases made during the lifetime of this account.<br><br>**Constraints**: `>= 0` | Integer getPurchasesTotal() | setPurchasesTotal(Integer purchasesTotal) |
| `RefundsTotal` | `Integer` | Optional | Total number of refunds made during the lifetime of this account.<br><br>**Constraints**: `>= 0` | Integer getRefundsTotal() | setRefundsTotal(Integer refundsTotal) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.BuyerHistory;
import app.cellpoint.us.api.payments.models.PasswordChangeType;
import java.io.IOException;

BuyerHistory buyerHistory = new BuyerHistory.Builder()
    .createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
    .emailModifedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
    .emailVerifiedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
    .passwordModifiedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
    .passwordHistoryType(PasswordChangeType.NEVER_CHANGED)
    .purchasesPastDay(0)
    .purchasesPastYear(7)
    .purchasesTotal(18)
    .refundsTotal(2)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

