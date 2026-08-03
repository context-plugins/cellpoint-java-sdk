
# Fulfilled Order

Contains the result of the order being fulfilled on the merchant's side.

Includes information on what was fulfilled and unfulfilled so CPD can
appropriately capture or cancel payments.

*This model accepts additional fields of type Object.*

## Structure

`FulfilledOrder`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `FulfillmentStatus` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. | FulfillmentStatus getFulfillmentStatus() | setFulfillmentStatus(FulfillmentStatus fulfillmentStatus) |
| `FulfilledOrderAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getFulfilledOrderAmount() | setFulfilledOrderAmount(NonNegativeAmount fulfilledOrderAmount) |
| `UnfulfilledOrderAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} | NonNegativeAmount getUnfulfilledOrderAmount() | setUnfulfilledOrderAmount(NonNegativeAmount unfulfilledOrderAmount) |
| `TaxLines` | [`List<FulfilledTaxLine>`](../../doc/models/fulfilled-tax-line.md) | Optional | - | List<FulfilledTaxLine> getTaxLines() | setTaxLines(List<FulfilledTaxLine> taxLines) |
| `LineItems` | [`List<FulfilledLineItem>`](../../doc/models/containers/fulfilled-line-item.md) | Optional | Represents a line item that has been fulfilled.<br><br>**Constraints**: *Minimum Items*: `1` | List<FulfilledLineItem> getLineItems() | setLineItems(List<FulfilledLineItem> lineItems) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.FulfilledOrder;
import app.cellpoint.us.api.payments.models.FulfilledProduct;
import app.cellpoint.us.api.payments.models.FulfilledTaxLine;
import app.cellpoint.us.api.payments.models.FulfillmentStatus;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Type11;
import app.cellpoint.us.api.payments.models.containers.FulfilledLineItem;
import java.io.IOException;
import java.util.Arrays;

FulfilledOrder fulfilledOrder = new FulfilledOrder.Builder(
    FulfillmentStatus.PARTIAL
)
.fulfilledOrderAmount(new NonNegativeAmount.Builder(
        "currency2",
        8L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.unfulfilledOrderAmount(new NonNegativeAmount.Builder(
        "currency2",
        220L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.taxLines(Arrays.asList(
        new FulfilledTaxLine.Builder(
            "Air Taxes and Fees",
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            FulfillmentStatus.FULFILLED
        )
        .code("code8")
        .authorizationGroupId("authorizationGroupId4")
        .fulfilledPrice(new Amount.Builder(
                "currency4",
                204L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new FulfilledTaxLine.Builder(
            "Other taxes",
            new NonNegativeAmount.Builder(
                "USD",
                5000L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            FulfillmentStatus.FULFILLED
        )
        .code("code8")
        .authorizationGroupId("authorizationGroupId4")
        .fulfilledPrice(new Amount.Builder(
                "currency4",
                204L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.lineItems(Arrays.asList(
        FulfilledLineItem.fromFulfilledProduct(
            new FulfilledProduct.Builder(
                Type11.PRODUCT,
                FulfillmentStatus.FULFILLED,
                "Deluxe Widget",
                "SKU-123",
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
            .fulfilledPrice(new Amount.Builder(
                    "currency4",
                    204L
                )
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build())
            .authorizationGroupId("authorizationGroupId0")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
    ))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

