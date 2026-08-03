
# Loyalty Account

Loyalty account information.

*This model accepts additional fields of type Object.*

## Structure

`LoyaltyAccount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Program` | `String` | Required | Name of the loyalty program. | String getProgram() | setProgram(String program) |
| `Number` | `String` | Required | Unique loyalty number associated with an individual customer. | String getNumber() | setNumber(String number) |
| `Tier` | `String` | Optional | Tier that customer has achieved in the program. | String getTier() | setTier(String tier) |
| `Joined` | `LocalDate` | Optional | Date that the program was joined by the customer. | LocalDate getJoined() | setJoined(LocalDate joined) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.LoyaltyAccount;
import java.io.IOException;

LoyaltyAccount loyaltyAccount = new LoyaltyAccount.Builder(
    "Airline SkyKilometers",
    "39455X23"
)
.tier("Lifetime Diamond")
.joined(DateTimeHelper.fromSimpleDate("2011-05-12"))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

