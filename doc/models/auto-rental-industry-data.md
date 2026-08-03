
# Auto Rental Industry Data

Auto rental data for the order.

*This model accepts additional fields of type Object.*

## Structure

`AutoRentalIndustryData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BookingReference` | `String` | Required | The booking reference number for the rental.<br><br>**Constraints**: *Minimum Length*: `1` | String getBookingReference() | setBookingReference(String bookingReference) |
| `Vehicle` | [`Vehicle`](../../doc/models/vehicle.md) | Required | A vehicle that is being rented from an automobile rental company. | Vehicle getVehicle() | setVehicle(Vehicle vehicle) |
| `IsSimilarModelAllowed` | `boolean` | Required | If the rental company allows a similar model to be rented if the requested model is not available. | boolean getIsSimilarModelAllowed() | setIsSimilarModelAllowed(boolean isSimilarModelAllowed) |
| `UnlimitedMiles` | `boolean` | Required | If the rental company allows unlimited miles. | boolean getUnlimitedMiles() | setUnlimitedMiles(boolean unlimitedMiles) |
| `Drivers` | [`List<Driver>`](../../doc/models/driver.md) | Required | The drivers of the vehicle.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<Driver> getDrivers() | setDrivers(List<Driver> drivers) |
| `CompanyName` | `String` | Required | The name of the rental company. | String getCompanyName() | setCompanyName(String companyName) |
| `PickupTime` | `LocalDateTime` | Required | The date and time to pickup the vehicle. | LocalDateTime getPickupTime() | setPickupTime(LocalDateTime pickupTime) |
| `ReturnTime` | `LocalDateTime` | Required | The date and time the vehicle must be returned before. | LocalDateTime getReturnTime() | setReturnTime(LocalDateTime returnTime) |
| `PickupLocation` | [`RentalLocation`](../../doc/models/rental-location.md) | Required | Location of Rental company. | RentalLocation getPickupLocation() | setPickupLocation(RentalLocation pickupLocation) |
| `ReturnLocation` | [`RentalLocation`](../../doc/models/rental-location.md) | Required | Location of Rental company. | RentalLocation getReturnLocation() | setReturnLocation(RentalLocation returnLocation) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.AutoRentalIndustryData;
import app.cellpoint.us.api.payments.models.Driver;
import app.cellpoint.us.api.payments.models.RentalLocation;
import app.cellpoint.us.api.payments.models.Vehicle;
import java.io.IOException;
import java.util.Arrays;

AutoRentalIndustryData autoRentalIndustryData = new AutoRentalIndustryData.Builder(
    "REF001",
    new Vehicle.Builder(
        "Standard-Sized SUV"
    )
    .vehicleType("SUV")
    .manufacturer("Ford")
    .model("Explorer")
    .numDoors(5)
    .passengerCapacity(5)
    .airconditioned(true)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    true,
    true,
    Arrays.asList(
        new Driver.Builder(
            "John",
            "Smith"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    "Rental Co.",
    DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00"),
    DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00"),
    new RentalLocation.Builder(
        "Rental Co. ORD",
        true,
        "123 Airways Road",
        "60666",
        "US"
    )
    .airportIataCode("ORD")
    .streetAddress2("streetAddress24")
    .officeBoxNumber("officeBoxNumber8")
    .locality("Chicago")
    .region("IL")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new RentalLocation.Builder(
        "Rental Co. ORD",
        true,
        "123 Airways Road",
        "60666",
        "US"
    )
    .airportIataCode("ORD")
    .streetAddress2("streetAddress20")
    .officeBoxNumber("officeBoxNumber2")
    .locality("Chicago")
    .region("IL")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

