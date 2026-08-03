
# Configuration

How to configure a given card scheme.

*This model accepts additional fields of type Object.*

## Structure

`Configuration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SecurityCode` | [`SecurityCode`](../../doc/models/security-code.md) | Optional | Configuration related to card security codes (e.g. CVVs). | SecurityCode getSecurityCode() | setSecurityCode(SecurityCode securityCode) |
| `CardNumber` | [`CardNumber`](../../doc/models/card-number.md) | Optional | - | CardNumber getCardNumber() | setCardNumber(CardNumber cardNumber) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardNumber;
import app.cellpoint.us.api.payments.models.Configuration;
import app.cellpoint.us.api.payments.models.SecurityCode;
import java.io.IOException;
import java.util.LinkedHashMap;

Configuration configuration = new Configuration.Builder()
    .securityCode(new SecurityCode.Builder(
        4,
        false
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .cardNumber(new CardNumber.Builder(
        19,
        19,
        new LinkedHashMap<String, String>() {{
            put("key0", "visualFormats9");
            put("key1", "visualFormats0");
            put("key2", "visualFormats1");
        }},
        "binRanges2",
        false
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

