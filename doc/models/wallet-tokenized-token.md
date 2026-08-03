
# Wallet Tokenized Token

Wallet tokenized card.

*This model accepts additional fields of type Object.*

## Structure

`WalletTokenizedToken`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Required | Card token identifier. Used for both cards and Apple Pay.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ctk_[a-zA-Z0-9]{22}$` | String getToken() | setToken(String token) |
| `ExpiresAt` | `LocalDateTime` | Optional, Read-only | When wallet token will expire.<br><br>TBD | LocalDateTime getExpiresAt() | setExpiresAt(LocalDateTime expiresAt) |
| `DisplayName` | `String` | Optional, Read-only | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. | String getDisplayName() | setDisplayName(String displayName) |
| `OrderId` | `String` | Optional, Read-only | **Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `Scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional, Read-only | - | CardScheme getScheme() | setScheme(CardScheme scheme) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.WalletTokenizedToken;
import java.io.IOException;

WalletTokenizedToken walletTokenizedToken = new WalletTokenizedToken.Builder(
    "ctk_5gP3tCHQfavrPJkcvJT8KC"
)
.expiresAt(DateTimeHelper.fromRfc8601DateTime("2027-08-24T14:15:22Z"))
.displayName("MasterCard 5678")
.orderId("orderId6")
.scheme(CardScheme.UNION_PAY)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

