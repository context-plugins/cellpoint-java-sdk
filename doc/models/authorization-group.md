
# Authorization Group

A means of grouping line items together into separate authorizations for Aggregate Payments.

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationGroup`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique id within the order for the authorization group.<br>If an authorization group exists, all line items must correspond to an appropriate authorization group. | String getId() | setId(String id) |
| `TotalAmount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total amount of authorization. Should match the total when adding all line items with authorization group identifier. | NonNegativeAmount getTotalAmount() | setTotalAmount(NonNegativeAmount totalAmount) |
| `ExternalSupplier` | `String` | Optional | Should only be specified for payments handled by an external supplier.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `100` | String getExternalSupplier() | setExternalSupplier(String externalSupplier) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AuthorizationGroup;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import java.io.IOException;

AuthorizationGroup authorizationGroup = new AuthorizationGroup.Builder(
    "PACKAGE",
    new NonNegativeAmount.Builder(
        "USD",
        101L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.externalSupplier("AIG")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

