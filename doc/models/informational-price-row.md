
# Informational Price Row

Row to show for informational pricing.

*This model accepts additional fields of type Object.*

## Structure

`InformationalPriceRow`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Title` | `String` | Required | Text to show the buyer, informing them of the title informational price row. | String getTitle() | setTitle(String title) |
| `Amount` | [`Amount`](../../doc/models/amount.md) | Required | The amount an item costs. | Amount getAmount() | setAmount(Amount amount) |
| `AmountDescriptor` | `String` | Optional | Optional descriptor that should appear with the amount.<br><br>This descriptor may not be available everywhere, depending on the design of the page. | String getAmountDescriptor() | setAmountDescriptor(String amountDescriptor) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.InformationalPriceRow;
import java.io.IOException;

InformationalPriceRow informationalPriceRow = new InformationalPriceRow.Builder(
    "US Transportation Tax",
    new Amount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.amountDescriptor("x3 Passengers")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

