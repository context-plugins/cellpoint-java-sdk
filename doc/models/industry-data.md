
# Industry Data

Industry specific data required based on agreements between merchant and acquirers and for fraud detection.

*This model accepts additional fields of type Object.*

## Structure

`IndustryData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AirlineData` | [`List<AirlineIndustryData>`](../../doc/models/airline-industry-data.md) | Optional | - | List<AirlineIndustryData> getAirlineData() | setAirlineData(List<AirlineIndustryData> airlineData) |
| `LodgingData` | [`List<LodgingIndustryData>`](../../doc/models/lodging-industry-data.md) | Optional | - | List<LodgingIndustryData> getLodgingData() | setLodgingData(List<LodgingIndustryData> lodgingData) |
| `AutoRentalData` | [`List<AutoRentalIndustryData>`](../../doc/models/auto-rental-industry-data.md) | Optional | - | List<AutoRentalIndustryData> getAutoRentalData() | setAutoRentalData(List<AutoRentalIndustryData> autoRentalData) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.AirlineIndustryData;
import app.cellpoint.us.api.payments.models.Airport;
import app.cellpoint.us.api.payments.models.AutoRentalIndustryData;
import app.cellpoint.us.api.payments.models.Carrier;
import app.cellpoint.us.api.payments.models.Codeshare;
import app.cellpoint.us.api.payments.models.Driver;
import app.cellpoint.us.api.payments.models.Gender;
import app.cellpoint.us.api.payments.models.IndustryData;
import app.cellpoint.us.api.payments.models.ItineraryType;
import app.cellpoint.us.api.payments.models.JourneySegment;
import app.cellpoint.us.api.payments.models.LodgingIndustryData;
import app.cellpoint.us.api.payments.models.Passenger;
import app.cellpoint.us.api.payments.models.PersonName;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.Property;
import app.cellpoint.us.api.payments.models.Room;
import app.cellpoint.us.api.payments.models.TravelJourney;
import app.cellpoint.us.api.payments.models.TravelLeg;
import app.cellpoint.us.api.payments.models.Vehicle;
import java.io.IOException;
import java.util.Arrays;

IndustryData industryData = new IndustryData.Builder()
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
    .build();
```

