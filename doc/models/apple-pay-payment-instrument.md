
# Apple Pay Payment Instrument

A payment instrument that is stored in the user's wallet.

*This model accepts additional fields of type Object.*

## Structure

`ApplePayPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. | PaymentMethod getMethod() | setMethod(PaymentMethod method) |
| `ApplePayPayment` | [`ApplePayInstrumentApplePayNode`](../../doc/models/apple-pay-instrument-apple-pay-node.md) | Required | Apple Pay token that was used in the payment. | ApplePayInstrumentApplePayNode getApplePayPayment() | setApplePayPayment(ApplePayInstrumentApplePayNode applePayPayment) |
| `BillingAddress` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. | PostalAddress getBillingAddress() | setBillingAddress(PostalAddress billingAddress) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.ApplePayInstrumentApplePayNode;
import app.cellpoint.us.api.payments.models.ApplePayPaymentInstrument;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PostalAddress;
import java.io.IOException;

ApplePayPaymentInstrument applePayPaymentInstrument = new ApplePayPaymentInstrument.Builder(
    PaymentMethod.APPLE_PAY,
    new ApplePayInstrumentApplePayNode.Builder(
        "ctk_abc123def4567637823727"
    )
    .scheme(CardScheme.VISA)
    .displayName("Visa 4242")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new PostalAddress.Builder(
        "123 Main St",
        "12345",
        "US"
    )
    .streetAddress2("streetAddress26")
    .officeBoxNumber("officeBoxNumber6")
    .locality("Anytown")
    .region("CA")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

