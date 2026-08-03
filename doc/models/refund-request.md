
# Refund Request

Contains the refund request object.

*This model accepts additional fields of type Object.*

## Structure

`RefundRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Optional, Read-only | Unique identifier for this refund action. | String getId() | setId(String id) |
| `Reason` | [`RefundReason`](../../doc/models/refund-reason.md) | Optional | Optional merchant-defined reason for the refund. | RefundReason getReason() | setReason(RefundReason reason) |
| `RefundType` | [`RefundType`](../../doc/models/refund-type.md) | Required | Type of refund to do, either partial or full. The actual refund however can be for any amount regardless of this type.<br>The reason being that there may be fees so the refund can be full even though some amount is kept. | RefundType getRefundType() | setRefundType(RefundType refundType) |
| `Amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Amount to refund.<br><br>- The currency must be the same as the one used to pay.<br>- The value must be equal to or smaller than the total paid amount minus the already refunded amount. | NonNegativeAmount getAmount() | setAmount(NonNegativeAmount amount) |
| `AuthorizationGroups` | [`List<AuthorizationGroup>`](../../doc/models/authorization-group.md) | Optional | A means of grouping line items together into separate authorizations for Aggregate Payments. | List<AuthorizationGroup> getAuthorizationGroups() | setAuthorizationGroups(List<AuthorizationGroup> authorizationGroups) |
| `Channel` | `String` | Optional | Merchant configured channels, must be 1-5 alpha-characters.<br><br>Typical examples include:<br><br>- IBE - Internet Booking Engine<br>- CC - Customer Care<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `5`, *Pattern*: `^[A-Z]{1,5}$` | String getChannel() | setChannel(String channel) |
| `Note` | `String` | Optional | Optional note to be added to the transaction. | String getNote() | setNote(String note) |
| `Custom` | `Map<String, Object>` | Optional | Custom data to send as part of the refund request. | Map<String, Object> getCustom() | setCustom(Map<String, Object> custom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.AuthorizationGroup;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.RefundReason;
import app.cellpoint.us.api.payments.models.RefundRequest;
import app.cellpoint.us.api.payments.models.RefundType;
import java.io.IOException;
import java.util.Arrays;
import java.util.LinkedHashMap;

RefundRequest refundRequest = new RefundRequest.Builder(
    RefundType.FULL,
    new NonNegativeAmount.Builder(
        "EUR",
        1000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.id("14067fc6-f03b-4436-ac5b-46ac5a3d4207")
.reason(new RefundReason.Builder(
        "code2",
        "description4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.authorizationGroups(Arrays.asList(
        new AuthorizationGroup.Builder(
            "INSURANCE",
            new NonNegativeAmount.Builder(
                "EUR",
                1000L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .externalSupplier("externalSupplier8")
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ))
.channel("MMB")
.note("This is a note about the refund.")
.custom(new LinkedHashMap<String, Object>() {{
        put("property1", ApiHelper.deserialize("{\"property2\":\"value\"}"));
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

