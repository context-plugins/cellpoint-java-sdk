
# Taxes and Fees Breakdown Page

Information to fill the taxes and fees breakdown page.

*This model accepts additional fields of type Object.*

## Structure

`TaxesAndFeesBreakdownPage`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Sections` | [`List<InformationalPriceSection>`](../../doc/models/informational-price-section.md) | Required | - | List<InformationalPriceSection> getSections() | setSections(List<InformationalPriceSection> sections) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.InformationalPriceRow;
import app.cellpoint.us.api.payments.models.InformationalPriceSection;
import app.cellpoint.us.api.payments.models.TaxesAndFeesBreakdownPage;
import app.cellpoint.us.api.payments.models.TotalRow;
import java.io.IOException;
import java.util.Arrays;

TaxesAndFeesBreakdownPage taxesAndFeesBreakdownPage = new TaxesAndFeesBreakdownPage.Builder(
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
.build();
```

