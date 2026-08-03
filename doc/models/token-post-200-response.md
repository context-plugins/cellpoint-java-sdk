
# Token Post 200 Response

Response object for a successful token request.

*This model accepts additional fields of type Object.*

## Structure

`TokenPost200Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccessToken` | `String` | Required | JWT access token with the allowed scope.<br><br>Token should be used as the value in `Authorization: Bearer TOKEN_HERE` request headers for future API calls. | String getAccessToken() | setAccessToken(String accessToken) |
| `Scope` | `String` | Optional | Scope of access for the token. | String getScope() | setScope(String scope) |
| `ExpiresIn` | `Integer` | Optional | How long the token is valid in seconds. | Integer getExpiresIn() | setExpiresIn(Integer expiresIn) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.TokenPost200Response;
import java.io.IOException;

TokenPost200Response tokenPost200Response = new TokenPost200Response.Builder(
    "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"
)
.scope("orders:write transactions:write")
.expiresIn(9000)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

