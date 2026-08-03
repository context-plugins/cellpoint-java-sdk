
# Related Refund

Contains the refund transaction that is being refunded.

*This model accepts additional fields of type Object.*

## Structure

`RelatedRefund`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `Amount` | [`RefundTransactionAmount`](../../doc/models/refund-transaction-amount.md) | Required | Amount that was attempted. | RefundTransactionAmount getAmount() | setAmount(RefundTransactionAmount amount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.RefundTransactionAmount;
import app.cellpoint.us.api.payments.models.RelatedRefund;
import java.io.IOException;

RelatedRefund relatedRefund = new RelatedRefund.Builder(
    "pay_s5raFzPCU3yqlVJiTcI7FN",
    new RefundTransactionAmount.Builder(
        "USD",
        1000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

