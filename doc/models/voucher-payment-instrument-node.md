
# Voucher Payment Instrument Node

A voucher payment instrument.

*This model accepts additional fields of type Object.*

## Structure

`VoucherPaymentInstrumentNode`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | **Constraints**: *Maximum Length*: `50` | String getId() | setId(String id) |
| `MerchantOrderReference` | `String` | Optional | Reference for identifying an order in the merchant's system. This is mandatory for some issuers, such as SWAV.<br><br>**Constraints**: *Maximum Length*: `50` | String getMerchantOrderReference() | setMerchantOrderReference(String merchantOrderReference) |
| `Issuer` | [`VoucherIssuer`](../../doc/models/voucher-issuer.md) | Required | Issuer of the voucher | VoucherIssuer getIssuer() | setIssuer(VoucherIssuer issuer) |
| `Number` | `String` | Optional | The type number of the voucher.<br><br>**Constraints**: *Maximum Length*: `50` | String getNumber() | setNumber(String number) |
| `Type` | [`VoucherType`](../../doc/models/voucher-type.md) | Optional | Type of voucher | VoucherType getType() | setType(VoucherType type) |
| `Owner` | [`Owner`](../../doc/models/owner.md) | Optional | - | Owner getOwner() | setOwner(Owner owner) |
| `Amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | The amount available on the voucher, at the latest transaction event. In a refund scenario, this is the amount that will be refunded to this voucher. | NonNegativeAmount getAmount() | setAmount(NonNegativeAmount amount) |
| `CreatedAt` | `LocalDateTime` | Optional | Date-time that asset was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `ExpiresAt` | `LocalDateTime` | Optional | Date-time that asset is set to expire. | LocalDateTime getExpiresAt() | setExpiresAt(LocalDateTime expiresAt) |
| `Custom` | `Map<String, String>` | Optional | Custom data to attach as a pass through for the voucher.<br><br>**No sensative data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. | Map<String, String> getCustom() | setCustom(Map<String, String> custom) |
| `IsValid` | `Boolean` | Optional | Indicates whether this voucher is currently valid and can be used for payment or refund operations.<br>This reflects the usability of the voucher at the time of the request considering issuer status,<br>activation, expiration and any other business rules. | Boolean getIsValid() | setIsValid(Boolean isValid) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Owner;
import app.cellpoint.us.api.payments.models.VoucherIssuer;
import app.cellpoint.us.api.payments.models.VoucherPaymentInstrumentNode;
import app.cellpoint.us.api.payments.models.VoucherType;
import java.io.IOException;

VoucherPaymentInstrumentNode voucherPaymentInstrumentNode = new VoucherPaymentInstrumentNode.Builder(
    "vch_abc123def456",
    VoucherIssuer.SWAV_PAYMENT_GATEWAY
)
.merchantOrderReference("PNR123")
.number("1100000000000001")
.type(VoucherType.VTC)
.owner(new Owner.Builder(
        "Jane",
        "Doe"
    )
    .id("own_ghi789jkl012")
    .loyaltyAccountId("loy_abc123")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.amount(new NonNegativeAmount.Builder(
        "USD",
        5000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.createdAt(DateTimeHelper.fromRfc8601DateTime("2023-01-01T12:00:00Z"))
.expiresAt(DateTimeHelper.fromRfc8601DateTime("2025-01-01T12:00:00Z"))
.isValid(true)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

