
# Order

Order object.

*This model accepts additional fields of type Object.*

## Structure

`Order`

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
| `PriceSummary` | [`PriceSummary`](../../doc/models/price-summary.md) | Required | Summary or breakdown of the pricing of each individual item<br>being purchased as part of an order, along with the total cost to the Buyer. | PriceSummary getPriceSummary() | setPriceSummary(PriceSummary priceSummary) |
| `Buyer` | [`Buyer`](../../doc/models/buyer.md) | Optional | Buyer information. | Buyer getBuyer() | setBuyer(Buyer buyer) |
| `IndustryData` | [`IndustryData`](../../doc/models/industry-data.md) | Optional | Industry specific data required based on agreements between merchant and acquirers and for fraud detection. | IndustryData getIndustryData() | setIndustryData(IndustryData industryData) |
| `Rewards` | [`List<Reward>`](../../doc/models/reward.md) | Optional | - | List<Reward> getRewards() | setRewards(List<Reward> rewards) |
| `SalesChannel` | [`SalesChannel`](../../doc/models/sales-channel.md) | Required | - IBE - Internet Booking Engine<br>- CC - Customer Care | SalesChannel getSalesChannel() | setSalesChannel(SalesChannel salesChannel) |
| `HppData` | [`HppData`](../../doc/models/hpp-data.md) | Required | HPP data for the order. | HppData getHppData() | setHppData(HppData hppData) |
| `Custom` | `Map<String, String>` | Optional | Custom data to attach to the order for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. | Map<String, String> getCustom() | setCustom(Map<String, String> custom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.AuthorizationGroupFull;
import app.cellpoint.us.api.payments.models.Breadcrumb;
import app.cellpoint.us.api.payments.models.CompletionRedirect;
import app.cellpoint.us.api.payments.models.HppData;
import app.cellpoint.us.api.payments.models.InformationalPriceRow;
import app.cellpoint.us.api.payments.models.InformationalPriceSection;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Order;
import app.cellpoint.us.api.payments.models.OrderCanceledReason;
import app.cellpoint.us.api.payments.models.OrderStatus;
import app.cellpoint.us.api.payments.models.OrderStatusType;
import app.cellpoint.us.api.payments.models.PageType;
import app.cellpoint.us.api.payments.models.PriceSummary;
import app.cellpoint.us.api.payments.models.Product;
import app.cellpoint.us.api.payments.models.SalesChannel;
import app.cellpoint.us.api.payments.models.Status;
import app.cellpoint.us.api.payments.models.TaxesAndFeesBreakdownPage;
import app.cellpoint.us.api.payments.models.TotalRow;
import app.cellpoint.us.api.payments.models.Type11;
import app.cellpoint.us.api.payments.models.Type16;
import app.cellpoint.us.api.payments.models.containers.LineItem;
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;

Order order = new Order.Builder(
    "PNR01",
    new PriceSummary.Builder(
        Arrays.asList(
            LineItem.fromProduct(
                new Product.Builder(
                    Type11.PRODUCT,
                    "Product 1",
                    "SKU-001",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        10000L
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        10000L
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .authorizationGroupId("authorizationGroupId8")
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        ),
        new NonNegativeAmount.Builder(
            "USD",
            10000L
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
    .taxLines(Arrays.asList(

        ))
    .subTotalPrice(new NonNegativeAmount.Builder(
            "USD",
            10000L
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .authorizationGroups(Arrays.asList(
            new AuthorizationGroupFull.Builder(
                "PACKAGE",
                new NonNegativeAmount.Builder(
                    "USD",
                    15000L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .externalSupplier("externalSupplier8")
            .statementDescriptor("Flight Package")
            .merchant("merchant0")
            .type(Type16.PAYMENT)
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new AuthorizationGroupFull.Builder(
                "INSURANCE",
                new NonNegativeAmount.Builder(
                    "USD",
                    20000L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .externalSupplier("externalSupplier8")
            .statementDescriptor("Travel Insurance")
            .merchant("INSURANCE_PROVIDER")
            .type(Type16.EXTERNAL)
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ))
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    SalesChannel.IBE,
    new HppData.Builder(
        new CompletionRedirect.Builder(
            "https://merchant-site.com/payments/success",
            "https://merchant-site.com/payments/cancel",
            "https://merchant-site.com/payments/failure"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new TaxesAndFeesBreakdownPage.Builder(
            Arrays.asList(
                new InformationalPriceSection.Builder(
                    Arrays.asList(
                        new InformationalPriceRow.Builder(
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
                        .build()
                    ),
                    new TotalRow.Builder(
                        "Total Taxes and Fees",
                        new Amount.Builder(
                            "USD",
                            101L
                        )
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .type("AIR")
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        Arrays.asList(
            new Breadcrumb.Builder(
                "Payment",
                Status.IN_PROGRESS
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    )
    .pageType(PageType.FULL_PAGE_REDIRECT)
    .callbackUrl("https://api.merchant-site.com/payments/cpd/callback")
    .onSitePaymentsRequired(Arrays.asList(
            new InformationalPriceSection.Builder(
                Arrays.asList(
                    new InformationalPriceRow.Builder(
                        "title6",
                        new Amount.Builder(
                            "currency2",
                            110L
                        )
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    )
                    .amountDescriptor("amountDescriptor0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                new TotalRow.Builder(
                    "title4",
                    new Amount.Builder(
                        "currency2",
                        110L
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .type("type4")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new InformationalPriceSection.Builder(
                Arrays.asList(
                    new InformationalPriceRow.Builder(
                        "title6",
                        new Amount.Builder(
                            "currency2",
                            110L
                        )
                        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                        .build()
                    )
                    .amountDescriptor("amountDescriptor0")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                new TotalRow.Builder(
                    "title4",
                    new Amount.Builder(
                        "currency2",
                        110L
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build()
            )
            .type("type4")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ))
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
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
.custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

