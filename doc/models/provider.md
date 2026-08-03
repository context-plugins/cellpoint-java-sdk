
# Provider

Provider that performed the fraud assessment.

*This model accepts additional fields of type Object.*

## Structure

`Provider`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Optional | Name of the fraud provider. | String getName() | setName(String name) |
| `ExternalId` | `String` | Optional | Provider's identifier for the fraud assessment. | String getExternalId() | setExternalId(String externalId) |
| `ExternalStatus` | `String` | Optional | Provider's status for the fraud assessment. | String getExternalStatus() | setExternalStatus(String externalStatus) |
| `ExternalCode` | `String` | Optional | Provider's response code for the fraud assessment. | String getExternalCode() | setExternalCode(String externalCode) |
| `ExternalDescription` | `String` | Optional | Details provided by the provider about the result. | String getExternalDescription() | setExternalDescription(String externalDescription) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Provider;
import java.io.IOException;

Provider provider = new Provider.Builder()
    .name("Accertify")
    .externalId("eaaa71e4-b174-4b54-922e-88470954c7c2")
    .externalStatus("PASSED")
    .externalCode("0202")
    .externalDescription("Details about success")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

