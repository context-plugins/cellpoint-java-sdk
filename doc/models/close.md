
# Close

Contains the closure request object.

*This model accepts additional fields of type Object.*

## Structure

`Close`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Note` | `String` | Optional | Note to be added to the transaction. | String getNote() | setNote(String note) |
| `Custom` | `Map<String, String>` | Optional | Custom data to attach to the closure request for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. | Map<String, String> getCustom() | setCustom(Map<String, String> custom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Close;
import java.io.IOException;
import java.util.LinkedHashMap;

Close close = new Close.Builder()
    .note("This is a note about the closure.")
    .custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

