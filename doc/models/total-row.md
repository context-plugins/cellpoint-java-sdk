
# Total Row

*This model accepts additional fields of type Object.*

## Structure

`TotalRow`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Required | Text to show the buyer, informing them of the title of the row with the total sum of taxes or fees. | String getTitle() | setTitle(String title) |
| `Amount` | [`Amount`](../../doc/models/amount.md) | Required | The amount an item costs. | Amount getAmount() | setAmount(Amount amount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.TotalRow;
import java.io.IOException;

TotalRow totalRow = new TotalRow.Builder(
    "Total Taxes and Fees",
    new Amount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

