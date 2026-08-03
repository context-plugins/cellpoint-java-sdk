
# Pay Pal Action

An action that needs to be completed by the end-user.

*This model accepts additional fields of type Object.*

## Structure

`PayPalAction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ActionType` | [`ActionType`](../../doc/models/action-type.md) | Required | Type of action to take. | ActionType getActionType() | setActionType(ActionType actionType) |
| `Id` | `String` | Required | External identifier of the order in PayPal's system. | String getId() | setId(String id) |
| `Url` | `String` | Required | Specifies the URL to redirect to. | String getUrl() | setUrl(String url) |
| `Method` | `String` | Required | The HTTP method required to make the related call. | String getMethod() | setMethod(String method) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ActionType;
import app.cellpoint.us.api.payments.models.PayPalAction;
import java.io.IOException;

PayPalAction payPalAction = new PayPalAction.Builder(
    ActionType.REDIRECT,
    "5O8739334X",
    "https://example.com/paypal-redirect",
    "POST"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

