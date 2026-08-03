
# Save Wallet Payment Token Request

Wrapper object for saving wallet token request

*This model accepts additional fields of type Object.*

## Structure

`SaveWalletPaymentTokenRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `WalletType` | [`WalletType`](../../doc/models/wallet-type.md) | Required | Digital wallet type | WalletType getWalletType() | setWalletType(WalletType walletType) |
| `Token` | `Object` | Required | Original wallet token with metadata, the one that is received from the wallet service. | Object getToken() | setToken(Object token) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.SaveWalletPaymentTokenRequest;
import app.cellpoint.us.api.payments.models.WalletType;
import java.io.IOException;

SaveWalletPaymentTokenRequest saveWalletPaymentTokenRequest = new SaveWalletPaymentTokenRequest.Builder(
    WalletType.APPLE_PAY,
    ApiHelper.deserialize("{\"walletToken\":\"\"}")
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

