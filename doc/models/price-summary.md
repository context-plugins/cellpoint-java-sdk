
# Price Summary

Summary or breakdown of the pricing of each individual item
being purchased as part of an order, along with the total cost to the Buyer.

*This model accepts additional fields of type Object.*

## Structure

`PriceSummary`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `LineItems` | [`List<LineItem>`](../../doc/models/containers/line-item.md) | Required | Represents a line item that is part of a bundle.<br><br>**Constraints**: *Minimum Items*: `1` | List<LineItem> getLineItems() | setLineItems(List<LineItem> lineItems) |
| `TaxLines` | [`List<Tax>`](../../doc/models/tax.md) | Optional | Tax lines to be added to the entire order. | List<Tax> getTaxLines() | setTaxLines(List<Tax> taxLines) |
| `SubTotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Total of all lineItems, excluding all taxes and fees. | NonNegativeAmount getSubTotalPrice() | setSubTotalPrice(NonNegativeAmount subTotalPrice) |
| `TotalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total cost of order to the buyer. Includes all taxes and fees. | NonNegativeAmount getTotalPrice() | setTotalPrice(NonNegativeAmount totalPrice) |
| `AuthorizationGroups` | [`List<AuthorizationGroupFull>`](../../doc/models/authorization-group-full.md) | Optional | > If an authorization group exists, all top-level line items must correspond to an appropriate authorization group.<br><br>A means of grouping line items together into separate authorizations for Aggregate Payments.<br><br>As an example, if a buyer has the following line items:<br><br>1. Flight<br>2. Airport Lounge Access<br>3. Hotel<br><br>And Flight + Airport Lounge Access should be an authorization, while hotel is a separate authorization, then two authorization groups should be created.<br><br>E.g.:<br><br>```json<br>[<br>  {<br>    "id": "PACKAGE",<br>    "totalAmount": {<br>      "currency": "USD",<br>      "value": 15000<br>    }<br>  },<br>  {<br>    "id": "INSURANCE",<br>    "totalAmount": {<br>      "currency": "USD",<br>      "value": 20000<br>    }<br>  }<br>]<br>```<br><br>**Constraints**: *Unique Items Required* | List<AuthorizationGroupFull> getAuthorizationGroups() | setAuthorizationGroups(List<AuthorizationGroupFull> authorizationGroups) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AuthorizationGroupFull;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PriceSummary;
import app.cellpoint.us.api.payments.models.Product;
import app.cellpoint.us.api.payments.models.Type11;
import app.cellpoint.us.api.payments.models.Type16;
import app.cellpoint.us.api.payments.models.containers.LineItem;
import java.io.IOException;
import java.util.Arrays;

PriceSummary priceSummary = new PriceSummary.Builder(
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
.build();
```

