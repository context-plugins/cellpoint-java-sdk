
# Tokenized Data

Card tokenized data.

*This model accepts additional fields of type Object.*

## Structure

`TokenizedData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Required | Card token identifier. Used for both cards and Apple Pay.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ctk_[a-zA-Z0-9]{22}$` | String getToken() | setToken(String token) |
| `ExpiresAt` | `LocalDateTime` | Optional, Read-only | When card token will expire.<br><br>Tokenized cards will last 15 minutes. If the card should be persisted longer term as a stored card, then the save card endpoint should be used. | LocalDateTime getExpiresAt() | setExpiresAt(LocalDateTime expiresAt) |
| `CardholderFullName` | `String` | Optional | Full name of the cardholder. As per IEC 7813, between 2-26 characters and using the T.50 character set.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `26`, *Pattern*: `^[-a-zA-Z'][-a-zA-Z'.!$%"#&*+,/:;=?@\\^_\x60~ ]{1,25}$` | String getCardholderFullName() | setCardholderFullName(String cardholderFullName) |
| `MaskedNumber` | `String` | Optional, Read-only | Masked Payment Card Number (PAN). As per IEC 7813, up to 19 digits.<br><br>At most the last four digits will be visible, and at least 6 digits will be replaced with '*'s.<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `19`, *Pattern*: `^[*]{6,}\d{0,4}$` | String getMaskedNumber() | setMaskedNumber(String maskedNumber) |
| `DisplayName` | `String` | Optional, Read-only | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. | String getDisplayName() | setDisplayName(String displayName) |
| `ExpiryMonth` | `String` | Optional, Read-only | The month at the end of which the card expires.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^\d{2}$` | String getExpiryMonth() | setExpiryMonth(String expiryMonth) |
| `ExpiryYear` | `String` | Optional, Read-only | The year in which the card expires.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^\d{2}$` | String getExpiryYear() | setExpiryYear(String expiryYear) |
| `OrderId` | `String` | Optional, Read-only | **Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.TokenizedData;
import java.io.IOException;

TokenizedData tokenizedData = new TokenizedData.Builder(
    "ctk_5gP3tCHQfavrPJkcvJT8KC"
)
.expiresAt(DateTimeHelper.fromRfc8601DateTime("2027-08-24T14:15:22Z"))
.cardholderFullName("John Francis Smith")
.maskedNumber("************0492")
.displayName("MasterCard 5678")
.expiryMonth("11")
.expiryYear("22")
.orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

