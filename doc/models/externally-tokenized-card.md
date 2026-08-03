
# Externally Tokenized Card

Card data encrypted by the Payment Service Provider (PSP).

*This model accepts additional fields of type Object.*

## Structure

`ExternallyTokenizedCard`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EncryptedCardData` | `String` | Required | The card data encrypted by the Payment Service Provider (PSP).<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `16384` | String getEncryptedCardData() | setEncryptedCardData(String encryptedCardData) |
| `Psp` | [`Psp`](../../doc/models/psp.md) | Required | Payment Service Provider (PSP) | Psp getPsp() | setPsp(Psp psp) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ExternallyTokenizedCard;
import app.cellpoint.us.api.payments.models.Psp;
import java.io.IOException;

ExternallyTokenizedCard externallyTokenizedCard = new ExternallyTokenizedCard.Builder(
    "eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlN....",
    Psp.FLEX_PAY
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

