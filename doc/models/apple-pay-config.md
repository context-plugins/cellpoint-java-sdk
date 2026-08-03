
# Apple Pay Config

Configuration for Apple Pay.

*This model accepts additional fields of type Object.*

## Structure

`ApplePayConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `String` | Required | Merchant identifier to be used for the payment | String getMerchantId() | setMerchantId(String merchantId) |
| `SupportedSchemes` | [`List<CardScheme>`](../../doc/models/card-scheme.md) | Required | Card Schemes(without configuration) supported for payment | List<CardScheme> getSupportedSchemes() | setSupportedSchemes(List<CardScheme> supportedSchemes) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ApplePayConfig;
import app.cellpoint.us.api.payments.models.CardScheme;
import java.io.IOException;
import java.util.Arrays;

ApplePayConfig applePayConfig = new ApplePayConfig.Builder(
    "merchant.app.companyname.api.payments.test",
    Arrays.asList(
        CardScheme.MASTERCARD,
        CardScheme.JCB
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

