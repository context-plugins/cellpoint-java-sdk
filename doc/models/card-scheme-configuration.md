
# Card Scheme Configuration

How to configure a given card scheme.

*This model accepts additional fields of type Object.*

## Structure

`CardSchemeConfiguration`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Required | Card Scheme networks connects acquiring banks to issuing banks so that a customer transaction can be verified.<br><br>Is a middle man that also provide additional services, such as data processing, international transactions, etc. | CardScheme getScheme() | setScheme(CardScheme scheme) |
| `Configuration` | [`Configuration`](../../doc/models/configuration.md) | Optional | How to configure a given card scheme. | Configuration getConfiguration() | setConfiguration(Configuration configuration) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardNumber;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.CardSchemeConfiguration;
import app.cellpoint.us.api.payments.models.Configuration;
import app.cellpoint.us.api.payments.models.SecurityCode;
import java.io.IOException;
import java.util.LinkedHashMap;

CardSchemeConfiguration cardSchemeConfiguration = new CardSchemeConfiguration.Builder(
    CardScheme.VISA
)
.configuration(new Configuration.Builder()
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
        .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

