
# Links

*This model accepts additional fields of type Object.*

## Structure

`Links`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `HppRedirect` | `String` | Optional | Buyer should be redirected to this url to proceed with payment on the HPP. | String getHppRedirect() | setHppRedirect(String hppRedirect) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Links;
import java.io.IOException;

Links links = new Links.Builder()
    .hppRedirect("https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

