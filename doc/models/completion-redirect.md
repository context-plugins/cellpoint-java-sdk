
# Completion Redirect

*This model accepts additional fields of type Object.*

## Structure

`CompletionRedirect`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SuccessUrl` | `String` | Required | Url that buyer should be redirected to, after successfully paying for the order. | String getSuccessUrl() | setSuccessUrl(String successUrl) |
| `CancelUrl` | `String` | Required | Url that buyer should be redirected to, after cancelling the order. | String getCancelUrl() | setCancelUrl(String cancelUrl) |
| `FailureUrl` | `String` | Required | Url that buyer should be redirected to, after a failure in paying for the order. | String getFailureUrl() | setFailureUrl(String failureUrl) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CompletionRedirect;
import java.io.IOException;

CompletionRedirect completionRedirect = new CompletionRedirect.Builder(
    "https://merchant-site.com/payments/success",
    "https://merchant-site.com/payments/cancel",
    "https://merchant-site.com/payments/failure"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

