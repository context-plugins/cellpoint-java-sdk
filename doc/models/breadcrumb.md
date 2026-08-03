
# Breadcrumb

*This model accepts additional fields of type Object.*

## Structure

`Breadcrumb`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Required | Title of the breadcrumb item. | String getTitle() | setTitle(String title) |
| `Status` | [`Status`](../../doc/models/status.md) | Required | Status of this breadcrumb item, so we can show it properly.<br><br>Options:<br><br>- `DONE`: Buyer has already completed this step.<br>- `IN_PROGRESS`: Buyer is currently on this step.<br>- `PENDING`: Buyer has yet to get to this step, it is in the future. | Status getStatus() | setStatus(Status status) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Breadcrumb;
import app.cellpoint.us.api.payments.models.Status;
import java.io.IOException;

Breadcrumb breadcrumb = new Breadcrumb.Builder(
    "Payment",
    Status.IN_PROGRESS
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

