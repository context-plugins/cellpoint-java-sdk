
# Card Config

Credit/Debit Card Payment Method that involves a card number (PAN), expiry, and security code.

*This model accepts additional fields of type Object.*

## Structure

`CardConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SupportedSchemes` | [`List<CardSchemeConfiguration>`](../../doc/models/card-scheme-configuration.md) | Required | Card Schemes supported for payment<br><br>**Constraints**: *Minimum Items*: `1` | List<CardSchemeConfiguration> getSupportedSchemes() | setSupportedSchemes(List<CardSchemeConfiguration> supportedSchemes) |
| `RequiredFields` | [`List<PaymentField>`](../../doc/models/payment-field.md) | Required | Required fields for processing a card payment<br><br>**Constraints**: *Minimum Items*: `4` | List<PaymentField> getRequiredFields() | setRequiredFields(List<PaymentField> requiredFields) |
| `MaxSplits` | `int` | Required | Maximum number of cards that the payment for the entire order can be split across | int getMaxSplits() | setMaxSplits(int maxSplits) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardConfig;
import app.cellpoint.us.api.payments.models.CardNumber;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.CardSchemeConfiguration;
import app.cellpoint.us.api.payments.models.Configuration;
import app.cellpoint.us.api.payments.models.PaymentField;
import app.cellpoint.us.api.payments.models.SecurityCode;
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;

CardConfig cardConfig = new CardConfig.Builder(
    Arrays.asList(
        new CardSchemeConfiguration.Builder(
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
        .build()
    ),
    Arrays.asList(
        PaymentField.CARD_NUMBER,
        PaymentField.CARD_SECURITY_CODE,
        PaymentField.CARD_EXPIRY,
        PaymentField.ADDRESS_OFFICE_BOX_NUMBER
    ),
    1
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

