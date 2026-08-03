
# Action Base

An action that needs to be completed by the end-user.

*This model accepts additional fields of type Object.*

## Structure

`ActionBase`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ActionType` | [`ActionType`](../../doc/models/action-type.md) | Required | Type of action to take. | ActionType getActionType() | setActionType(ActionType actionType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ActionBase;
import app.cellpoint.us.api.payments.models.ActionType;
import java.io.IOException;

ActionBase actionBase = new ActionBase.Builder(
    ActionType.REDIRECT
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

