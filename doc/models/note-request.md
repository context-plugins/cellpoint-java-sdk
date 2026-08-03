
# Note Request

Request object for creating a note.

*This model accepts additional fields of type Object.*

## Structure

`NoteRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EntityId` | `String` | Required | Unique identifier of whatever ID we decide to use. | String getEntityId() | setEntityId(String entityId) |
| `EntityType` | `String` | Required | Type of the ID that's connected to the note. | String getEntityType() | setEntityType(String entityType) |
| `Text` | `String` | Required | The text of the note. | String getText() | setText(String text) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.NoteRequest;
import java.io.IOException;

NoteRequest noteRequest = new NoteRequest.Builder(
    "ord_1234567890",
    "TRANSACTION_EVENT",
    "This is a note about the transaction."
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

