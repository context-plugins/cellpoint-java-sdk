
# Card Number

*This model accepts additional fields of type Object.*

## Structure

`CardNumber`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MinimumDigits` | `int` | Required | Minimum number of digits allowable for the card number.<br><br>**Constraints**: `>= 9`, `<= 19` | int getMinimumDigits() | setMinimumDigits(int minimumDigits) |
| `MaximumDigits` | `int` | Required | Maximum number of digits allowable for the card number.<br><br>**Constraints**: `>= 9`, `<= 19` | int getMaximumDigits() | setMaximumDigits(int maximumDigits) |
| `VisualFormats` | `Map<String, String>` | Required | How the card number should be visually displayed for a given number of digits.<br><br>Example:<br><br>```<br>  "16": "4,4,4,4"<br>```<br><br>Would say that for card numbers with 16 digts, show the numbers in 4,4,4,4 chunks.<br><br>So the number 1234123412341234 should show as:<br>1234-1234-1234-1234 | Map<String, String> getVisualFormats() | setVisualFormats(Map<String, String> visualFormats) |
| `BinRanges` | `String` | Required | Location of file to retrieve bin ranges for this card scheme.<br><br>These bin ranges can be used to identify the card. | String getBinRanges() | setBinRanges(String binRanges) |
| `LuhnVerifiable` | `boolean` | Required | If numbers for this card scheme are verifiable using Luhn's algorithm or not. | boolean getLuhnVerifiable() | setLuhnVerifiable(boolean luhnVerifiable) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardNumber;
import java.io.IOException;
import java.util.LinkedHashMap;

CardNumber cardNumber = new CardNumber.Builder(
    16,
    19,
    new LinkedHashMap<String, String>() {{
        put("16", "4,4,4,4");
    }},
    "https://api.cellpointdigital.com/storage/binRanges/VISA/VISA-1691574983.csv",
    true
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

