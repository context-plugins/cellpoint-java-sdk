
# Order Extended

Order extended with additional information.

*This model accepts additional fields of type Object.*

## Structure

`OrderExtended`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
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
import app.cellpoint.us.api.payments.models.Account;
import app.cellpoint.us.api.payments.models.AccountStatus;
import app.cellpoint.us.api.payments.models.AccountType;
import app.cellpoint.us.api.payments.models.AirlineIndustryData;
import app.cellpoint.us.api.payments.models.Airport;
import app.cellpoint.us.api.payments.models.Amount;
import app.cellpoint.us.api.payments.models.AuthorizationGroupFull;
import app.cellpoint.us.api.payments.models.AutoRentalIndustryData;
import app.cellpoint.us.api.payments.models.Breadcrumb;
import app.cellpoint.us.api.payments.models.Buyer;
import app.cellpoint.us.api.payments.models.Carrier;
import app.cellpoint.us.api.payments.models.Codeshare;
import app.cellpoint.us.api.payments.models.CompletePersonName;
import app.cellpoint.us.api.payments.models.CompletionRedirect;
import app.cellpoint.us.api.payments.models.Driver;
import app.cellpoint.us.api.payments.models.Gender;
import app.cellpoint.us.api.payments.models.HppData;
import app.cellpoint.us.api.payments.models.IndustryData;
import app.cellpoint.us.api.payments.models.InformationalPriceRow;
import app.cellpoint.us.api.payments.models.InformationalPriceSection;
import app.cellpoint.us.api.payments.models.ItineraryType;
import app.cellpoint.us.api.payments.models.JourneySegment;
import app.cellpoint.us.api.payments.models.LodgingIndustryData;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.OrderExtended;
import app.cellpoint.us.api.payments.models.PageType;
import app.cellpoint.us.api.payments.models.Passenger;
import app.cellpoint.us.api.payments.models.PersonName;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.PriceSummary;
import app.cellpoint.us.api.payments.models.Product;
import app.cellpoint.us.api.payments.models.Property;
import app.cellpoint.us.api.payments.models.Reward;
import app.cellpoint.us.api.payments.models.Room;
import app.cellpoint.us.api.payments.models.SalesChannel;
import app.cellpoint.us.api.payments.models.Status;
import app.cellpoint.us.api.payments.models.TaxesAndFeesBreakdownPage;
import app.cellpoint.us.api.payments.models.TotalRow;
import app.cellpoint.us.api.payments.models.TravelJourney;
import app.cellpoint.us.api.payments.models.TravelLeg;
import app.cellpoint.us.api.payments.models.Type11;
import app.cellpoint.us.api.payments.models.Type16;
import app.cellpoint.us.api.payments.models.Vehicle;
import app.cellpoint.us.api.payments.models.containers.LineItem;
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;

OrderExtended orderExtended = new OrderExtended.Builder(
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
.buyer(new Buyer.Builder(
        false,
        "merchantCustomerId4"
    )
    .name(new CompletePersonName.Builder(
            "givenName4",
            "familyName8"
        )
        .middleName("middleName8")
        .namePrefix("namePrefix2")
        .nameSuffix("nameSuffix0")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .account(new Account.Builder(
            "username0",
            "emailAddress0"
        )
        .accountType(AccountType.INDIVIDUAL)
        .accountStatus(AccountStatus.SUSPENDED)
        .accountLevel("accountLevel2")
        .dateOfBirth(DateTimeHelper.fromSimpleDate("2016-03-13"))
        .gender(Gender.OTHER)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .locale("locale8")
    .country("country4")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.industryData(new IndustryData.Builder()
        .airlineData(Arrays.asList(
            new AirlineIndustryData.Builder(
                "pnr2",
                ItineraryType.ONE_WAY,
                Arrays.asList(
                    new Passenger.Builder(
                        "givenName2",
                        "familyName6",
                        "id8",
                        "type2"
                    )
                    .middleName("middleName6")
                    .namePrefix("namePrefix0")
                    .nameSuffix("nameSuffix2")
                    .dateOfBirth(DateTimeHelper.fromSimpleDate("2016-03-13"))
                    .gender(Gender.MALE)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Passenger.Builder(
                        "givenName2",
                        "familyName6",
                        "id8",
                        "type2"
                    )
                    .middleName("middleName6")
                    .namePrefix("namePrefix0")
                    .nameSuffix("nameSuffix2")
                    .dateOfBirth(DateTimeHelper.fromSimpleDate("2016-03-13"))
                    .gender(Gender.MALE)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new TravelJourney.Builder(
                        JourneySegment.MULTI_CITY_9,
                        Arrays.asList(
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build()
                        )
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new TravelJourney.Builder(
                        JourneySegment.MULTI_CITY_9,
                        Arrays.asList(
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build()
                        )
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new AirlineIndustryData.Builder(
                "pnr2",
                ItineraryType.ONE_WAY,
                Arrays.asList(
                    new Passenger.Builder(
                        "givenName2",
                        "familyName6",
                        "id8",
                        "type2"
                    )
                    .middleName("middleName6")
                    .namePrefix("namePrefix0")
                    .nameSuffix("nameSuffix2")
                    .dateOfBirth(DateTimeHelper.fromSimpleDate("2016-03-13"))
                    .gender(Gender.MALE)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Passenger.Builder(
                        "givenName2",
                        "familyName6",
                        "id8",
                        "type2"
                    )
                    .middleName("middleName6")
                    .namePrefix("namePrefix0")
                    .nameSuffix("nameSuffix2")
                    .dateOfBirth(DateTimeHelper.fromSimpleDate("2016-03-13"))
                    .gender(Gender.MALE)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                Arrays.asList(
                    new TravelJourney.Builder(
                        JourneySegment.MULTI_CITY_9,
                        Arrays.asList(
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build()
                        )
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new TravelJourney.Builder(
                        JourneySegment.MULTI_CITY_9,
                        Arrays.asList(
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build(),
                            new TravelLeg.Builder(
                                "id0",
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                new Airport.Builder(
                                    "country8",
                                    "name4",
                                    "iataCode0"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
                            )
                            .bookingClassCode("bookingClassCode2")
                            .serviceLevel("serviceLevel6")
                            .carrier(new Carrier.Builder(
                                    "code0",
                                    "name2"
                                )
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                .build())
                            .flightNumber("flightNumber0")
                            .codeshare(new Codeshare.Builder()
                                    .operatingCarrier(new Carrier.Builder(
                                        "code8",
                                        "name0"
                                    )
                                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                                    .operatingFlightNumber("operatingFlightNumber2")
                                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                                    .build())
                            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                            .build()
                        )
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ))
        .lodgingData(Arrays.asList(
            new LodgingIndustryData.Builder(
                "bookingReference0",
                DateTimeHelper.fromSimpleDate("2016-03-13"),
                DateTimeHelper.fromSimpleDate("2016-03-13"),
                Arrays.asList(
                    new PersonName.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new PersonName.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new PersonName.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                new Property.Builder(
                    "name8",
                    "code6",
                    new PostalAddress.Builder(
                        "streetAddress10",
                        "postalCode8",
                        "country0"
                    )
                    .streetAddress2("streetAddress20")
                    .officeBoxNumber("officeBoxNumber2")
                    .locality("locality6")
                    .region("region2")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Phone.Builder(
                        "phoneNumber0",
                        "phoneCountryCode8"
                    )
                    .isPhoneVerified(false)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .email("email8")
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                Arrays.asList(
                    new Room.Builder(
                        "id0",
                        "roomType0",
                        "bedType0",
                        "description0"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Room.Builder(
                        "id0",
                        "roomType0",
                        "bedType0",
                        "description0"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .groupName("groupName8")
            .groupCode("groupCode2")
            .brandName("brandName4")
            .brandCode("brandCode0")
            .numberOfGuests(128)
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build(),
            new LodgingIndustryData.Builder(
                "bookingReference0",
                DateTimeHelper.fromSimpleDate("2016-03-13"),
                DateTimeHelper.fromSimpleDate("2016-03-13"),
                Arrays.asList(
                    new PersonName.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new PersonName.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new PersonName.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                new Property.Builder(
                    "name8",
                    "code6",
                    new PostalAddress.Builder(
                        "streetAddress10",
                        "postalCode8",
                        "country0"
                    )
                    .streetAddress2("streetAddress20")
                    .officeBoxNumber("officeBoxNumber2")
                    .locality("locality6")
                    .region("region2")
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Phone.Builder(
                        "phoneNumber0",
                        "phoneCountryCode8"
                    )
                    .isPhoneVerified(false)
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
                .email("email8")
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                Arrays.asList(
                    new Room.Builder(
                        "id0",
                        "roomType0",
                        "bedType0",
                        "description0"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Room.Builder(
                        "id0",
                        "roomType0",
                        "bedType0",
                        "description0"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                )
            )
            .groupName("groupName8")
            .groupCode("groupCode2")
            .brandName("brandName4")
            .brandCode("brandCode0")
            .numberOfGuests(128)
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ))
        .autoRentalData(Arrays.asList(
            new AutoRentalIndustryData.Builder(
                "bookingReference8",
                new Vehicle.Builder(
                    "description6"
                )
                .vehicleType("vehicleType4")
                .manufacturer("manufacturer0")
                .model("model4")
                .numDoors(174)
                .passengerCapacity(100)
                .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                .build(),
                false,
                false,
                Arrays.asList(
                    new Driver.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Driver.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build(),
                    new Driver.Builder(
                        "givenName2",
                        "familyName6"
                    )
                    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
                    .build()
                ),
                "companyName8",
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                null,
                null
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        ))
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
.rewards(Arrays.asList(
        new Reward.Builder(
            158,
            "rewardProgram8",
            "rewardName6",
            "description0"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

