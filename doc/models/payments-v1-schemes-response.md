
# Payments V1 Schemes Response

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1SchemesResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CardSchemes` | [`List<CardScheme>`](../../doc/models/card-scheme.md) | Optional | - | List<CardScheme> getCardSchemes() | setCardSchemes(List<CardScheme> cardSchemes) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.PaymentsV1SchemesResponse;
import java.io.IOException;
import java.util.Arrays;

PaymentsV1SchemesResponse paymentsV1SchemesResponse = new PaymentsV1SchemesResponse.Builder()
    .cardSchemes(Arrays.asList(
        CardScheme.VISA,
        CardScheme.UATP
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

