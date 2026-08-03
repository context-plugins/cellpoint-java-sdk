
# Order Status

Status on the order level.

*This model accepts additional fields of type Object.*

## Structure

`OrderStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`OrderStatusType`](../../doc/models/order-status-type.md) | Required | Status of the order.<br><br><table><br>  <thead><br>    <tr><br>      <th>Type</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>ACTIVE</td><br>      <td>Order is currently active and is pending payment.</td><br>    </tr><br>    <tr><br>      <td>CANCELED</td><br>      <td>Order has been canceled. See `reason` for why order has been canceled.</td><br>    </tr><br>    <tr><br>      <td>PAID</td><br>      <td>Order has been fully paid for by the buyer. There are now transactions associated with the order.</td><br>    </tr><br>    <tr><br>      <td>FULFILLED</td><br>      <td>Order has been fulfilled by the merchant.</td><br>    </tr><br>    <tr><br>      <td>COMPLETED</td><br>      <td>Order has been marked as complete and all transactions have been captured.</td><br>    </tr><br>  </tbody><br></table><br> | OrderStatusType getType() | setType(OrderStatusType type) |
| `Reason` | [`OrderCanceledReason`](../../doc/models/order-canceled-reason.md) | Optional | Reason that the order was canceled.<br><br>Will only be sent if order state is `CANCELED`.<br><br><table><br>  <thead><br>    <tr><br>      <th>Type</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>ABANDONED</td><br>      <td>Order has been abandoned. Time is out to complete payment. Please create a new order.</td><br>    </tr><br>    <tr><br>      <td>FULFILLMENT_FAILURE</td><br>      <td>Order was unable to be fulfilled by the merchant. All transactions have been canceled.</td><br>    </tr><br>    <tr><br>      <td>FRAUD_REJECT</td><br>      <td>Order was canceled due to the detection of fraud.</td><br>    </tr><br>    <tr><br>      <td>MAXIMUM_NUMBER_OF_PAYMENT_ATTEMPTS_EXCEEDED</td><br>      <td>Order was canceled because the maximum number of payment attempts has been exceeded on every possible payment method</td><br>    </tr><br>  </tbody><br></table><br> | OrderCanceledReason getReason() | setReason(OrderCanceledReason reason) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.OrderCanceledReason;
import app.cellpoint.us.api.payments.models.OrderStatus;
import app.cellpoint.us.api.payments.models.OrderStatusType;
import java.io.IOException;

OrderStatus orderStatus = new OrderStatus.Builder(
    OrderStatusType.ACTIVE
)
.reason(OrderCanceledReason.ABANDONED)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

