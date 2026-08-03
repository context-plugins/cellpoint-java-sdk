
# Search Vouchers Request

Search vouchers request.

*This model accepts additional fields of type Object.*

## Structure

`SearchVouchersRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `OrderId` | `String` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `Owners` | [`List<PersonName>`](../../doc/models/person-name.md) | Required | List of owners with issued vouchers | List<PersonName> getOwners() | setOwners(List<PersonName> owners) |
| `Issuer` | [`VoucherIssuer`](../../doc/models/voucher-issuer.md) | Required | Issuer of the voucher | VoucherIssuer getIssuer() | setIssuer(VoucherIssuer issuer) |
| `VoucherType` | [`VoucherType`](../../doc/models/voucher-type.md) | Required | Type of voucher | VoucherType getVoucherType() | setVoucherType(VoucherType voucherType) |
| `MerchantOrderReference` | `String` | Required | Reference for identifying an order.<br><br>**Constraints**: *Minimum Length*: `6`, *Maximum Length*: `7` | String getMerchantOrderReference() | setMerchantOrderReference(String merchantOrderReference) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PersonName;
import app.cellpoint.us.api.payments.models.SearchVouchersRequest;
import app.cellpoint.us.api.payments.models.VoucherIssuer;
import app.cellpoint.us.api.payments.models.VoucherType;
import java.io.IOException;
import java.util.Arrays;

SearchVouchersRequest searchVouchersRequest = new SearchVouchersRequest.Builder(
    Arrays.asList(
        new PersonName.Builder(
            "John",
            "Doe"
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
    VoucherIssuer.SWAV_PAYMENT_GATEWAY,
    VoucherType.VTC,
    "PNR123"
)
.orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

