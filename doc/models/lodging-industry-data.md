
# Lodging Industry Data

Lodging industry data for the order.

*This model accepts additional fields of type Object.*

## Structure

`LodgingIndustryData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BookingReference` | `String` | Required | Reference number for the booking<br><br>**Constraints**: *Minimum Length*: `1` | String getBookingReference() | setBookingReference(String bookingReference) |
| `GroupName` | `String` | Optional | Name of the lodging group | String getGroupName() | setGroupName(String groupName) |
| `GroupCode` | `String` | Optional | Code of the lodging group | String getGroupCode() | setGroupCode(String groupCode) |
| `BrandName` | `String` | Optional | Name of the lodging brand | String getBrandName() | setBrandName(String brandName) |
| `BrandCode` | `String` | Optional | Code of the lodging brand | String getBrandCode() | setBrandCode(String brandCode) |
| `CheckInDate` | `LocalDate` | Required | The date of check-in. | LocalDate getCheckInDate() | setCheckInDate(LocalDate checkInDate) |
| `CheckOutDate` | `LocalDate` | Required | The date of check-out. | LocalDate getCheckOutDate() | setCheckOutDate(LocalDate checkOutDate) |
| `NumberOfGuests` | `Integer` | Optional | Number of guests staying at the lodging | Integer getNumberOfGuests() | setNumberOfGuests(Integer numberOfGuests) |
| `Guests` | [`List<PersonName>`](../../doc/models/person-name.md) | Required | **Constraints**: *Minimum Items*: `1` | List<PersonName> getGuests() | setGuests(List<PersonName> guests) |
| `Property` | [`Property`](../../doc/models/property.md) | Required | Details of the property where the lodging is located | Property getProperty() | setProperty(Property property) |
| `CustomerServicePhone` | [`Phone`](../../doc/models/phone.md) | Optional | Phone number for customer service at the lodging | Phone getCustomerServicePhone() | setCustomerServicePhone(Phone customerServicePhone) |
| `FireSafetyIndicator` | `Boolean` | Optional | Defines if the facility conforms to the Hotel and Motel Fire Safety Act of 1990 or similar legislation | Boolean getFireSafetyIndicator() | setFireSafetyIndicator(Boolean fireSafetyIndicator) |
| `Rooms` | [`List<Room>`](../../doc/models/room.md) | Required | **Constraints**: *Minimum Items*: `1` | List<Room> getRooms() | setRooms(List<Room> rooms) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.LodgingIndustryData;
import app.cellpoint.us.api.payments.models.PersonName;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.Property;
import app.cellpoint.us.api.payments.models.Room;
import java.io.IOException;
import java.util.Arrays;

LodgingIndustryData lodgingIndustryData = new LodgingIndustryData.Builder(
    "REF001",
    DateTimeHelper.fromSimpleDate("2024-11-15"),
    DateTimeHelper.fromSimpleDate("2024-11-16"),
    Arrays.asList(
        new PersonName.Builder(
            "John",
            "Smith"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    new Property.Builder(
        "Hilton San Francisco Union Square",
        "HSFUS",
        new PostalAddress.Builder(
            "1600 Amphitheatre Pkwy",
            "94043",
            "US"
        )
        .streetAddress2("Apt 200")
        .officeBoxNumber("P.O. Box 37")
        .locality("Mountain View")
        .region("CA")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build(),
        new Phone.Builder(
            "1234567890",
            "+1767"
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
            "HH-1234",
            "DELUXE",
            "KING",
            "Deluxe room with king bed"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.groupName("Hilton Worldwide")
.groupCode("HH")
.brandName("Hilton Hotels & Resorts")
.brandCode("HI")
.numberOfGuests(2)
.fireSafetyIndicator(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

