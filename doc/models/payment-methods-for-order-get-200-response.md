
# Payment Methods for Order Get 200 Response

Available payment methods for the order.

*This model accepts additional fields of type Object.*

## Structure

`PaymentMethodsForOrderGet200Response`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AvailablePaymentMethods` | [`List<PaymentMethod>`](../../doc/models/payment-method.md) | Required | **Constraints**: *Unique Items Required* | List<PaymentMethod> getAvailablePaymentMethods() | setAvailablePaymentMethods(List<PaymentMethod> availablePaymentMethods) |
| `CardMethodConfiguration` | [`CardConfig`](../../doc/models/card-config.md) | Optional | Credit/Debit Card Payment Method that involves a card number (PAN), expiry, and security code. | CardConfig getCardMethodConfiguration() | setCardMethodConfiguration(CardConfig cardMethodConfiguration) |
| `ApplePayMethodConfiguration` | [`ApplePayConfig`](../../doc/models/apple-pay-config.md) | Optional | Configuration for Apple Pay. | ApplePayConfig getApplePayMethodConfiguration() | setApplePayMethodConfiguration(ApplePayConfig applePayMethodConfiguration) |
| `PaypalMethodConfiguration` | [`PaypalConfig`](../../doc/models/paypal-config.md) | Optional | Configuration for PayPal. | PaypalConfig getPaypalMethodConfiguration() | setPaypalMethodConfiguration(PaypalConfig paypalMethodConfiguration) |
| `UpliftMethodConfiguration` | [`UpliftConfig`](../../doc/models/uplift-config.md) | Optional | Configuration for Uplift. | UpliftConfig getUpliftMethodConfiguration() | setUpliftMethodConfiguration(UpliftConfig upliftMethodConfiguration) |
| `VoucherMethodConfiguration` | [`VoucherConfig`](../../doc/models/voucher-config.md) | Optional | Configuration for Voucher. | VoucherConfig getVoucherMethodConfiguration() | setVoucherMethodConfiguration(VoucherConfig voucherMethodConfiguration) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ApplePayConfig;
import app.cellpoint.us.api.payments.models.CardConfig;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.CardSchemeConfiguration;
import app.cellpoint.us.api.payments.models.PaymentField;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentMethodsForOrderGet200Response;
import app.cellpoint.us.api.payments.models.PaypalConfig;
import app.cellpoint.us.api.payments.models.UpliftConfig;
import app.cellpoint.us.api.payments.models.VoucherConfig;
import app.cellpoint.us.api.payments.models.VoucherIssuer;
import java.io.IOException;
import java.util.Arrays;

PaymentMethodsForOrderGet200Response paymentMethodsForOrderGet200Response = new PaymentMethodsForOrderGet200Response.Builder(
    Arrays.asList(
        PaymentMethod.CARD
    )
)
.cardMethodConfiguration(new CardConfig.Builder(
        Arrays.asList(
            null,
            new CardSchemeConfiguration.Builder(
                null
            )
            .build(),
            new CardSchemeConfiguration.Builder(
                null
            )
            .build()
        ),
        Arrays.asList(
            PaymentField.ADDRESS_POSTAL_CODE,
            PaymentField.ADDRESS_COUNTRY
        ),
        68
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.applePayMethodConfiguration(new ApplePayConfig.Builder(
        "merchantId6",
        Arrays.asList(
            CardScheme.MASTERCARD
        )
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.paypalMethodConfiguration(new PaypalConfig.Builder(
        "clientId0"
    )
    .merchantId("merchantId2")
    .bnCode("bnCode6")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.upliftMethodConfiguration(new UpliftConfig.Builder(
        "upId2"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.voucherMethodConfiguration(new VoucherConfig.Builder(
        VoucherIssuer.SWAV_PAYMENT_GATEWAY,
        218
    )
    .maxAmount(240)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

