
# Card Instrument Card Node

Card that was used in the payment.

*This model accepts additional fields of type Object.*

## Structure

`CardInstrumentCardNode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Required | Card token identifier. Used for both cards and Apple Pay.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ctk_[a-zA-Z0-9]{22}$` | String getToken() | setToken(String token) |
| `Scheme` | `Object` | Optional | - | Object getScheme() | setScheme(Object scheme) |
| `CardholderFullName` | `String` | Optional | Full name of the cardholder. As per IEC 7813, between 2-26 characters and using the T.50 character set.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `26`, *Pattern*: `^[-a-zA-Z'][-a-zA-Z'.!$%"#&*+,/:;=?@\\^_\x60~ ]{1,25}$` | String getCardholderFullName() | setCardholderFullName(String cardholderFullName) |
| `MaskedNumber` | `String` | Optional, Read-only | Masked Payment Card Number (PAN). As per IEC 7813, up to 19 digits.<br><br>At most the last four digits will be visible, and at least 6 digits will be replaced with '*'s.<br><br>**Constraints**: *Minimum Length*: `8`, *Maximum Length*: `19`, *Pattern*: `^[*]{6,}\d{0,4}$` | String getMaskedNumber() | setMaskedNumber(String maskedNumber) |
| `DisplayName` | `String` | Optional, Read-only | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. | String getDisplayName() | setDisplayName(String displayName) |
| `FundingType` | [`FundingType`](../../doc/models/funding-type.md) | Optional, Read-only | - | FundingType getFundingType() | setFundingType(FundingType fundingType) |
| `Country` | `String` | Optional, Read-only | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `IssuingBank` | `String` | Optional, Read-only | - | String getIssuingBank() | setIssuingBank(String issuingBank) |
| `Category` | [`Category`](../../doc/models/category.md) | Optional, Read-only | - | Category getCategory() | setCategory(Category category) |
| `Level` | `String` | Optional, Read-only | **Constraints**: *Maximum Length*: `50` | String getLevel() | setLevel(String level) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.Category;
import app.cellpoint.us.api.payments.models.FundingType;
import java.io.IOException;

CardInstrumentCardNode cardInstrumentCardNode = new CardInstrumentCardNode.Builder(
    "ctk_5gP3tCHQfavrPJkcvJT8KC"
)
.scheme(ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.cardholderFullName("John Francis Smith")
.maskedNumber("************0492")
.displayName("MasterCard 5678")
.fundingType(FundingType.CREDIT)
.issuingBank("CITIBANK N.A.")
.category(Category.CONSUMER)
.level("Infinite")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

