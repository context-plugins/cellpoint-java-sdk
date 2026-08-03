
# Room

Details of a room

*This model accepts additional fields of type Object.*

## Structure

`Room`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for the room | String getId() | setId(String id) |
| `RoomType` | `String` | Required | Type of room | String getRoomType() | setRoomType(String roomType) |
| `BedType` | `String` | Required | Type of bed in the room | String getBedType() | setBedType(String bedType) |
| `Description` | `String` | Required | Description of the room | String getDescription() | setDescription(String description) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Room;
import java.io.IOException;

Room room = new Room.Builder(
    "HH-1234",
    "DELUXE",
    "KING",
    "Deluxe room with king bed"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

