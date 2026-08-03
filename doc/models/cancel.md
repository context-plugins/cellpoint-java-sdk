
# Cancel

Contains the cancel request object.

*This model accepts additional fields of type Object.*

## Structure

`Cancel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional, Read-only | Unique identifier for this cancel action. | String getId() | setId(String id) |
| `CancelAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getCancelAmount() | setCancelAmount(NonNegativeAmount cancelAmount) |
| `Note` | `String` | Optional | Optional note to be added to the transaction. | String getNote() | setNote(String note) |
| `Custom` | `Map<String, String>` | Optional | Custom data to attach to the cancel request for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. | Map<String, String> getCustom() | setCustom(Map<String, String> custom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Cancel;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import java.io.IOException;
import java.util.LinkedHashMap;

Cancel cancel = new Cancel.Builder()
    .id("14067fc6-f03b-4436-ac5b-46ac5a3d4207")
    .cancelAmount(new NonNegativeAmount.Builder(
        "currency4",
        114L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
    .note("This is a note about the cancel.")
    .custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

