
# Client Assertion

Defines the requested permissions for the client.

*This model accepts additional fields of type Object.*

## Structure

`ClientAssertion`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `GrantType` | `String` | Optional | The type of grant requested. This must be `client_credentials`. | String getGrantType() | setGrantType(String grantType) |
| `ClientAssertionType` | `String` | Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. | String getClientAssertionType() | setClientAssertionType(String clientAssertionType) |
| `ClientId` | `String` | Optional | The client ID, as provided by Cellpoint. | String getClientId() | setClientId(String clientId) |
| `Audience` | [`Audience`](../../doc/models/audience.md) | Optional | The intended audience for the client assertion. | Audience getAudience() | setAudience(Audience audience) |
| `Scope` | `String` | Optional | The requested permissions for the client. A space separated list of permissions. | String getScope() | setScope(String scope) |
| `ClientAssertion` | `String` | Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ | String getClientAssertion() | setClientAssertion(String clientAssertion) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Audience;
import app.cellpoint.us.api.payments.models.ClientAssertion;
import java.io.IOException;

ClientAssertion clientAssertion = new ClientAssertion.Builder()
    .grantType("client_credentials")
    .clientAssertionType("urn:ietf:params:oauth:client-assertion-type:jwt-bearer")
    .clientId("abc93563")
    .audience(Audience.PAYMENTS)
    .scope("orders:read orders:write")
    .clientAssertion("jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

