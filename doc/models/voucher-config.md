
# Voucher Config

Configuration for Voucher.

*This model accepts additional fields of type Object.*

## Structure

`VoucherConfig`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Issuer` | [`VoucherIssuer`](../../doc/models/voucher-issuer.md) | Required | Issuer of the voucher | VoucherIssuer getIssuer() | setIssuer(VoucherIssuer issuer) |
| `MaxVouchers` | `int` | Required | The maximum number of vouchers that can be used for this order. | int getMaxVouchers() | setMaxVouchers(int maxVouchers) |
| `MaxAmount` | `Integer` | Optional | The maximum amount that can be authorized with voucher in this order.<br>In most cases, this is the total amount of "PACKAGE" authorization group on the order. | Integer getMaxAmount() | setMaxAmount(Integer maxAmount) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.VoucherConfig;
import app.cellpoint.us.api.payments.models.VoucherIssuer;
import java.io.IOException;

VoucherConfig voucherConfig = new VoucherConfig.Builder(
    VoucherIssuer.SWAV_PAYMENT_GATEWAY,
    8
)
.maxAmount(30000)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

