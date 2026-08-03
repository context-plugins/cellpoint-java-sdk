
# Refund Order Group Post 201 Response

Response containing the refunds created.

*This model accepts additional fields of type Object.*

## Structure

`RefundOrderGroupPost201Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Refunds` | [`List<RefundItem>`](../../doc/models/refund-item.md) | Required | - | List<RefundItem> getRefunds() | setRefunds(List<RefundItem> refunds) |
| `Custom` | `Object` | Required | Custom data associated with the refund. | Object getCustom() | setCustom(Object custom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.RefundOrderGroupPost201Response;
import java.io.IOException;
import java.util.Arrays;

RefundOrderGroupPost201Response refundOrderGroupPost201Response = new RefundOrderGroupPost201Response.Builder(
    Arrays.asList(

    ),
    ApiHelper.deserialize("{\"customField\":\"customFieldValue\"}")
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

