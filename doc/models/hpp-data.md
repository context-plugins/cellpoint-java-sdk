
# Hpp Data

HPP data for the order.

*This model accepts additional fields of type Object.*

## Structure

`HppData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PageType` | [`PageType`](../../doc/models/page-type.md) | Optional | Type of page to use for the Hosted Payment Page.<br><br>**Default**: `PageType.FULL_PAGE_REDIRECT` | PageType getPageType() | setPageType(PageType pageType) |
| `CompletionRedirect` | [`CompletionRedirect`](../../doc/models/completion-redirect.md) | Required | - | CompletionRedirect getCompletionRedirect() | setCompletionRedirect(CompletionRedirect completionRedirect) |
| `CallbackUrl` | `String` | Optional | Url that should receive callback api calls. | String getCallbackUrl() | setCallbackUrl(String callbackUrl) |
| `TaxesAndFeesBreakdownPage` | [`TaxesAndFeesBreakdownPage`](../../doc/models/taxes-and-fees-breakdown-page.md) | Required | Information to fill the taxes and fees breakdown page. | TaxesAndFeesBreakdownPage getTaxesAndFeesBreakdownPage() | setTaxesAndFeesBreakdownPage(TaxesAndFeesBreakdownPage taxesAndFeesBreakdownPage) |
| `Breadcrumbs` | [`List<Breadcrumb>`](../../doc/models/breadcrumb.md) | Required | Breadcrumbs to show at the top of the page, indicating the buyer's progress through the entire booking and payment process. | List<Breadcrumb> getBreadcrumbs() | setBreadcrumbs(List<Breadcrumb> breadcrumbs) |
| `OnSitePaymentsRequired` | [`List<InformationalPriceSection>`](../../doc/models/informational-price-section.md) | Optional | Payments that will be required when the buyer is physically present on-site.<br><br>These are not processed as part of this order and<br>all information passed in this node is purely for display purposes. | List<InformationalPriceSection> getOnSitePaymentsRequired() | setOnSitePaymentsRequired(List<InformationalPriceSection> onSitePaymentsRequired) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.Breadcrumb;
import app.cellpoint.us.api.payments.models.CompletionRedirect;
import app.cellpoint.us.api.payments.models.HppData;
import app.cellpoint.us.api.payments.models.InformationalPriceRow;
import app.cellpoint.us.api.payments.models.InformationalPriceSection;
import app.cellpoint.us.api.payments.models.PageType;
import app.cellpoint.us.api.payments.models.Status;
import app.cellpoint.us.api.payments.models.TaxesAndFeesBreakdownPage;
import app.cellpoint.us.api.payments.models.TotalRow;
import java.io.IOException;
import java.util.Arrays;

HppData hppData = new HppData.Builder(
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
.build();
```

