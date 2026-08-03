
# Payment Processor

Acquirer or Payment Service Provider (PSP) that processed the payment.

*This model accepts additional fields of type Object.*

## Structure

`PaymentProcessor`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` | String getName() | setName(String name) |
| `Mid` | `String` | Optional | Merchant Id (MID) used with the payment processor. | String getMid() | setMid(String mid) |
| `ExternalTransactionId` | `String` | Optional | Transaction Identifer in the external payment processor's system. | String getExternalTransactionId() | setExternalTransactionId(String externalTransactionId) |
| `AuthorizationCode` | `String` | Optional | Authorization code received from payment processor. | String getAuthorizationCode() | setAuthorizationCode(String authorizationCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import java.io.IOException;

PaymentProcessor paymentProcessor = new PaymentProcessor.Builder(
    "Chase"
)
.mid("MERCHANT-ID-123")
.externalTransactionId("CHASEsID-5115-4fb0-aaeb-bd7d92ecbbc2")
.authorizationCode("authorizationCode")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

