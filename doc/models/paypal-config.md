
# Paypal Config

Configuration for PayPal.

*This model accepts additional fields of type Object.*

## Structure

`PaypalConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ClientId` | `String` | Required | Merchant's PayPal client ID | String getClientId() | setClientId(String clientId) |
| `MerchantId` | `String` | Optional | Merchant's PayPal merchant ID | String getMerchantId() | setMerchantId(String merchantId) |
| `BnCode` | `String` | Optional | Merchant's PayPal business number code, used for tracking and reporting. | String getBnCode() | setBnCode(String bnCode) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaypalConfig;
import java.io.IOException;

PaypalConfig paypalConfig = new PaypalConfig.Builder(
    "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6"
)
.merchantId("FY4YC66TBU3EW")
.bnCode("FLAVORsb-i478hj29867728_XY")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

