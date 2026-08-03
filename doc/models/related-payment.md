
# Related Payment

Contains the payment transaction that is being refunded.

*This model accepts additional fields of type Object.*

## Structure

`RelatedPayment`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `Amount` | [`PaymentTransactionRefundedAmount`](../../doc/models/payment-transaction-refunded-amount.md) | Required | Amount refunded from a captured transaction. | PaymentTransactionRefundedAmount getAmount() | setAmount(PaymentTransactionRefundedAmount amount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentTransactionRefundedAmount;
import app.cellpoint.us.api.payments.models.RelatedPayment;
import java.io.IOException;

RelatedPayment relatedPayment = new RelatedPayment.Builder(
    "pay_abc123kjhg76asdfgewjhg",
    new PaymentTransactionRefundedAmount.Builder(
        "USD",
        10000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

