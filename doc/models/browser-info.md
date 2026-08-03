
# Browser Info

Information about the browser a buyer is using during their purchase.

*This model accepts additional fields of type Object.*

## Structure

`BrowserInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CookieEnabled` | `boolean` | Required | Boolean value indicating if the buyer's browser has enabled cookies.<br>This should be obtained by using the browser's `navigator.cookieEnabled` property. | boolean getCookieEnabled() | setCookieEnabled(boolean cookieEnabled) |
| `Language` | `String` | Required | The `navigator.language` value of the buyer's browser (as defined in IETF BCP 47).<br>This should be obtained by using the browser's `navigator.language` property.<br><br>**Constraints**: *Pattern*: `^[a-z]{2,4}(-[A-Z][a-z]{3})?(-([A-Z]{2}\|[0-9]{3}))?$` | String getLanguage() | setLanguage(String language) |
| `Screen` | [`Screen`](../../doc/models/screen.md) | Required | Buyer screen data. | Screen getScreen() | setScreen(Screen screen) |
| `UserAgent` | `String` | Required | The user agent value of the buyer's browser. | String getUserAgent() | setUserAgent(String userAgent) |
| `Capabilities` | [`Capabilities`](../../doc/models/capabilities.md) | Required | - | Capabilities getCapabilities() | setCapabilities(Capabilities capabilities) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.BrowserInfo;
import app.cellpoint.us.api.payments.models.Capabilities;
import app.cellpoint.us.api.payments.models.Screen;
import java.io.IOException;

BrowserInfo browserInfo = new BrowserInfo.Builder(
    true,
    "en-US",
    new Screen.Builder(
        1080,
        768,
        32
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    "Mozilla/5.0 (Windows NT 10.0; rv:100.0) Gecko/20100101 Firefox/100.0",
    new Capabilities.Builder()
        .supportsApplePay(true)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

