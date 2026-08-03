
# Reward

Rewards that will be earned by a buyer post-purchase.

*This model accepts additional fields of type Object.*

## Structure

`Reward`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AmountEarned` | `int` | Required | Number of reward type earned, i.e. number of points.<br><br>**Constraints**: `>= 0` | int getAmountEarned() | setAmountEarned(int amountEarned) |
| `RewardProgram` | `String` | Required | Name of reward program that buyer is earning rewards with. | String getRewardProgram() | setRewardProgram(String rewardProgram) |
| `RewardName` | `String` | Required | Name of type of reward, i.e. "Points". | String getRewardName() | setRewardName(String rewardName) |
| `Description` | `String` | Required | - | String getDescription() | setDescription(String description) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Reward;
import java.io.IOException;

Reward reward = new Reward.Builder(
    1325,
    "Air Rewards",
    "Points",
    "Earn 1,325 Air Points per member"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

