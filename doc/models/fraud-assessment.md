
# Fraud Assessment

Assessment of if the transaction chance of fraud is considered acceptable or not.

*This model accepts additional fields of type Object.*

## Structure

`FraudAssessment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`Type18`](../../doc/models/type-18.md) | Optional | Type of fraud assessment being performed.<br><br>Options:<br><br>  <table><br>    <thead><br>      <tr><br>        <th>Type</th><br>        <th>Description</th><br>      </tr><br>    </thead><br>    <tbody><br>      <tr><br>        <td>PRE_AUTHORIZATION</td><br>        <td>Assessment is performed before authorization.</td><br>      </tr><br>      <tr><br>        <td>POST_AUTHORIZATION</td><br>        <td>Assessment is performed after authorization.</td><br>      </tr><br>    </tbody><br>  </table><br> | Type18 getType() | setType(Type18 type) |
| `Status` | [`Status1`](../../doc/models/status-1.md) | Optional | The status of the fraud assessment. | Status1 getStatus() | setStatus(Status1 status) |
| `CreatedAt` | `LocalDateTime` | Optional, Read-only | When the fraud assessment was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `ReviewedAt` | `LocalDateTime` | Optional, Read-only | When the fraud assessment was reviewed. | LocalDateTime getReviewedAt() | setReviewedAt(LocalDateTime reviewedAt) |
| `Provider` | [`Provider`](../../doc/models/provider.md) | Optional | Provider that performed the fraud assessment. | Provider getProvider() | setProvider(Provider provider) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.FraudAssessment;
import app.cellpoint.us.api.payments.models.Provider;
import app.cellpoint.us.api.payments.models.Status1;
import app.cellpoint.us.api.payments.models.Type18;
import java.io.IOException;

FraudAssessment fraudAssessment = new FraudAssessment.Builder()
    .type(Type18.POST_AUTHORIZATION)
    .status(Status1.ACCEPTED)
    .createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
    .reviewedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
    .provider(new Provider.Builder()
        .name("Accertify")
        .externalId("eaaa71e4-b174-4b54-922e-88470954c7c2")
        .externalStatus("PASSED")
        .externalCode("0202")
        .externalDescription("Details about success")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

