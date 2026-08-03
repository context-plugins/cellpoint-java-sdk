
# Capture

Contains the request object that is being sent on manual captures

*This model accepts additional fields of type Object.*

## Structure

`Capture`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CaptureAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getCaptureAmount() | setCaptureAmount(NonNegativeAmount captureAmount) |
| `Note` | `String` | Optional | Optional note to be added to the transaction. | String getNote() | setNote(String note) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Capture;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import java.io.IOException;

Capture capture = new Capture.Builder(
    new NonNegativeAmount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.note("This is a note about the capture.")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

