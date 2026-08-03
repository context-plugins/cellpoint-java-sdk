
# Wallet Tokenized Token Identification

Card identification details.

*This model accepts additional fields of type Object.*

## Structure

`WalletTokenizedTokenIdentification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional, Read-only | - | CardScheme getScheme() | setScheme(CardScheme scheme) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.WalletTokenizedTokenIdentification;
import java.io.IOException;

WalletTokenizedTokenIdentification walletTokenizedTokenIdentification = new WalletTokenizedTokenIdentification.Builder()
    .scheme(CardScheme.UNION_PAY)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

