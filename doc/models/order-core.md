
# Order Core

Core information about the order.

*This model accepts additional fields of type Object.*

## Structure

`OrderCore`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional, Read-only | **Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `Status` | [`OrderStatus`](../../doc/models/order-status.md) | Optional, Read-only | - | OrderStatus getStatus() | setStatus(OrderStatus status) |
| `HasAcceptedTermsAndConditions` | `Boolean` | Optional | Whether the Terms and Conditions have been accepted.<br>Before the order can transition to a PAID state, the terms and conditions must be accepted.<br>See the `confirm-payments` and `authorize` operations. | Boolean getHasAcceptedTermsAndConditions() | setHasAcceptedTermsAndConditions(Boolean hasAcceptedTermsAndConditions) |
| `MerchantOrderReference` | `String` | Required | Reference for identifying an order. | String getMerchantOrderReference() | setMerchantOrderReference(String merchantOrderReference) |
| `OrderGroupId` | `String` | Optional | Unique Identifier to use to create an Order Group.<br><br>An Order Group will allow for new orders to be linked against this order in the future.<br><br>Currently, we only support this feature if this id is passed at order creation time.<br>Orders created without this cannot have it added to them later.<br><br>To link another order against this, make a call to [Create Connected Order](#tag/Orders/operation/create-connected-order). with a new order.<br><br>> Note: It is on the callers side to generate the unique id for this. It could be a UUID or something that hold business significance.<br><br>> **Creation of an order will fail, if this field has a value, that already exists.**<br><br>> **Creation of a connected order will fail, if this field is specified, as it should instead be specified as part of the URL.**<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `50` | String getOrderGroupId() | setOrderGroupId(String orderGroupId) |
| `CreatedAt` | `LocalDateTime` | Optional, Read-only | When the order was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `ExpiresAt` | `LocalDateTime` | Optional, Read-only | When the order expires for payment.<br><br>If no payments have been taken by this time,<br>the order will be canceled with the reason of `ABANDONED` | LocalDateTime getExpiresAt() | setExpiresAt(LocalDateTime expiresAt) |
| `PaidAt` | `LocalDateTime` | Optional, Read-only | When the order has finished being paid for.<br><br>At this time, there should be transactions with authorizations to cover the complete amount of the order. | LocalDateTime getPaidAt() | setPaidAt(LocalDateTime paidAt) |
| `CanceledAt` | `LocalDateTime` | Optional, Read-only | When the order was canceled.<br><br>Cancel reason can be found in `status.reason`. | LocalDateTime getCanceledAt() | setCanceledAt(LocalDateTime canceledAt) |
| `FulfilledAt` | `LocalDateTime` | Optional, Read-only | When the order was fulfilled. | LocalDateTime getFulfilledAt() | setFulfilledAt(LocalDateTime fulfilledAt) |
| `CompletedAt` | `LocalDateTime` | Optional, Read-only | When the order has been completed and closed. | LocalDateTime getCompletedAt() | setCompletedAt(LocalDateTime completedAt) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional, Read-only | Total price of order to the buyer.<br>Is the same as `priceSummary.totalPrice` | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `FulfilledOrderAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional, Read-only | Total Amount in the order that was fulfilled by merchant during their fulfillment process.<br><br>Merchant sends the `fulfilledOrderAmount` in the [/orders/\<orderId\>/fulfillments endpoint](#tag/Orders/operation/fulfill-order). | NonNegativeAmount getFulfilledOrderAmount() | setFulfilledOrderAmount(NonNegativeAmount fulfilledOrderAmount) |
| `ProcessingFeesAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional, Read-only | Total amount of processing fees added to the order total, which is paid by the buyer.<br><br>Applicable only when a payment method requires a fee for processing payment.<br><br>If the `totalPrice` of the order is $1000, but the buyer uses a payment method with a $10 fee,<br>then `processingFeesAmount` would be $10 and `paymentAmount` will be $1010. | NonNegativeAmount getProcessingFeesAmount() | setProcessingFeesAmount(NonNegativeAmount processingFeesAmount) |
| `PaymentAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional, Read-only | Total amount paid by a buyer.<br><br>If order `status` is `PAID`, it is equal to the sum of `totalPrice` and `processingFeesAmount`.<br><br>If order `status` is `FULFILLED` or `COMPLETED`, it is the sum of `fulfilledOrderAmount` and `processingFeesAmount`. | NonNegativeAmount getPaymentAmount() | setPaymentAmount(NonNegativeAmount paymentAmount) |
| `Links` | [`Links`](../../doc/models/links.md) | Optional, Read-only | - | Links getLinks() | setLinks(Links links) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.OrderCanceledReason;
import app.cellpoint.us.api.payments.models.OrderCore;
import app.cellpoint.us.api.payments.models.OrderStatus;
import app.cellpoint.us.api.payments.models.OrderStatusType;
import java.io.IOException;

OrderCore orderCore = new OrderCore.Builder(
    "PNR01"
)
.id("ord_s5raFzPCU3yqlVJiTcI7FN")
.status(new OrderStatus.Builder(
        OrderStatusType.ACTIVE
    )
    .reason(OrderCanceledReason.FULFILLMENT_FAILURE)
    .additionalProperty("state", ApiHelper.deserialize("\"PENDING\""))
    .additionalProperty("description", ApiHelper.deserialize("\"The order failed to be fulfilled.\\nThe reason for the failure is given in the `reason` field.\\n\""))
    .build())
.hasAcceptedTermsAndConditions(false)
.orderGroupId("SPNR123-20241102")
.createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.expiresAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.paidAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.canceledAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.fulfilledAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.completedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.totalPrice(new NonNegativeAmount.Builder(
        "USD",
        10000L
    )
    .build())
.fulfilledOrderAmount(new NonNegativeAmount.Builder(
        "USD",
        5000L
    )
    .build())
.processingFeesAmount(new NonNegativeAmount.Builder(
        "USD",
        100L
    )
    .build())
.paymentAmount(new NonNegativeAmount.Builder(
        "USD",
        10000L
    )
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

