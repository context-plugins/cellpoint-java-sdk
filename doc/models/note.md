
# Note

Represents a note associated with a specific entity, such as a transaction or order.

*This model accepts additional fields of type Object.*

## Structure

`Note`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for the note. | String getId() | setId(String id) |
| `EntityType` | `String` | Required | Type of the entity associated with the note, such as "PAYMENT_EVENT" or "ORDER". | String getEntityType() | setEntityType(String entityType) |
| `EntityId` | `String` | Required | Unique identifier of the entity associated with the note, such as an order or transaction. | String getEntityId() | setEntityId(String entityId) |
| `Text` | `String` | Required | The text content of the note. | String getText() | setText(String text) |
| `CreatedAt` | `LocalDateTime` | Required | The date and time when the note was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `CreatedBy` | `String` | Required | Identifier of the user or system that created the note. | String getCreatedBy() | setCreatedBy(String createdBy) |
| `ActionType` | `String` | Optional | Type of action associated with the note, such as "CREATE", "UPDATE", or "DELETE". | String getActionType() | setActionType(String actionType) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Note;
import java.io.IOException;

Note note = new Note.Builder(
    "not_s5raFzPCU3yqlVJiTcI7FN",
    "PAYMENT_EVENT",
    "ord_s5raFzPCU3yqlVJiTcI7FN",
    "This is a note about the transaction.",
    DateTimeHelper.fromRfc8601DateTime("2023-02-03T12:22:22Z"),
    "abiodun.alugbin@cellpointmobile.com"
)
.actionType("Cancel")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

