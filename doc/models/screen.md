
# Screen

Buyer screen data.

*This model accepts additional fields of type Object.*

## Structure

`Screen`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ScreenWidth` | `int` | Required | The total width of the buyer's device screen in pixels.<br>This should be obtained by using the browser's `screen.width` property. | int getScreenWidth() | setScreenWidth(int screenWidth) |
| `ScreenHeight` | `int` | Required | The total height of the buyer's device screen in pixels.<br>This should be obtained by using the browser's `screen.height` property. | int getScreenHeight() | setScreenHeight(int screenHeight) |
| `ColorDepth` | `int` | Required | The color depth of the buyer's browser in bits per pixel.<br>This should be obtained by using the browser's `screen.colorDepth` property.<br><br>Accepted values: 1, 4, 8, 15, 16, 24, 30, 32 or 48 bit color depth." | int getColorDepth() | setColorDepth(int colorDepth) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Screen;
import java.io.IOException;

Screen screen = new Screen.Builder(
    1080,
    768,
    32
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

