
# Card Identification

Card identification details.

*This model accepts additional fields of type Object.*

## Structure

`CardIdentification`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional, Read-only | - | CardScheme getScheme() | setScheme(CardScheme scheme) |
| `FundingType` | [`FundingType`](../../doc/models/funding-type.md) | Optional, Read-only | - | FundingType getFundingType() | setFundingType(FundingType fundingType) |
| `Country` | `String` | Optional, Read-only | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` | String getCountry() | setCountry(String country) |
| `IssuingBank` | `String` | Optional, Read-only | - | String getIssuingBank() | setIssuingBank(String issuingBank) |
| `Category` | [`Category`](../../doc/models/category.md) | Optional, Read-only | - | Category getCategory() | setCategory(Category category) |
| `Level` | `String` | Optional, Read-only | **Constraints**: *Maximum Length*: `50` | String getLevel() | setLevel(String level) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardIdentification;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.Category;
import app.cellpoint.us.api.payments.models.FundingType;
import java.io.IOException;

CardIdentification cardIdentification = new CardIdentification.Builder()
    .scheme(CardScheme.AMERICAN_EXPRESS)
    .fundingType(FundingType.CREDIT)
    .country("country2")
    .issuingBank("CITIBANK N.A.")
    .category(Category.CONSUMER)
    .level("Infinite")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build();
```

