
# Wallet Instrument Wallet Node

Wallet token that was used in the payment.

*This model accepts additional fields of type Object.*

## Structure

`WalletInstrumentWalletNode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `WalletType` | [`WalletType`](../../doc/models/wallet-type.md) | Required | Digital wallet type | WalletType getWalletType() | setWalletType(WalletType walletType) |
| `Token` | `String` | Required | Card token identifier. Used for both cards and Apple Pay.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ctk_[a-zA-Z0-9]{22}$` | String getToken() | setToken(String token) |
| `Scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional | Card Scheme networks connects acquiring banks to issuing banks so that a customer transaction can be verified.<br><br>Is a middle man that also provide additional services, such as data processing, international transactions, etc. | CardScheme getScheme() | setScheme(CardScheme scheme) |
| `DisplayName` | `String` | Optional, Read-only | Display Payment Card Name.<br><br>A string, suitable for display, that describes the card.<br><br>For debit and credit cards, the display name often includes the card brand and the last four digits of the credit card number when available, for example: “************0492”, “Visa 1233”, “MasterCard 5678”, “AmEx 9876”. For Apple Pay Cash cards, the display name is “Apple Pay Cash”. However, there is no guarantee about the display name’s content or format.<br><br>To protect the user’s privacy, Apple Pay sets the display name only after the user authorizes the purchase. | String getDisplayName() | setDisplayName(String displayName) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.WalletInstrumentWalletNode;
import app.cellpoint.us.api.payments.models.WalletType;
import java.io.IOException;

WalletInstrumentWalletNode walletInstrumentWalletNode = new WalletInstrumentWalletNode.Builder(
    WalletType.APPLE_PAY,
    "ctk_abc123def4568dj3h27sa9"
)
.scheme(CardScheme.VISA)
.displayName("Visa 4242")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

