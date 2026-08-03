
# Payment Methods Search Vouchers Post 200 Response

Available vouchers

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodsSearchVouchersPost200Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Vouchers` | [`List<VoucherPaymentInstrument>`](../../doc/models/voucher-payment-instrument.md) | Required | **Constraints**: *Unique Items Required* | List<VoucherPaymentInstrument> getVouchers() | setVouchers(List<VoucherPaymentInstrument> vouchers) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.Owner;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentMethodsSearchVouchersPost200Response;
import app.cellpoint.us.api.payments.models.VoucherIssuer;
import app.cellpoint.us.api.payments.models.VoucherPaymentInstrument;
import app.cellpoint.us.api.payments.models.VoucherType;
import java.io.IOException;
import java.util.Arrays;

PaymentMethodsSearchVouchersPost200Response paymentMethodsSearchVouchersPost200Response = new PaymentMethodsSearchVouchersPost200Response.Builder(
    Arrays.asList(
        new VoucherPaymentInstrument.Builder(
            PaymentMethod.VOUCHER,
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
            .id("id4")
            .loyaltyAccountId("loyaltyAccountId4")
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .amount(new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build())
        .createdAt(DateTimeHelper.fromRfc8601DateTime("2023-01-01T12:00:00Z"))
        .expiresAt(DateTimeHelper.fromRfc8601DateTime("2025-01-01T12:00:00Z"))
        .isValid(true)
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    )
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

