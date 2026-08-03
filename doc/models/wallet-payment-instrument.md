
# Wallet Payment Instrument

A payment instrument that is stored in the user's wallet.

*This model accepts additional fields of type Object.*

## Structure

`WalletPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. | PaymentMethod getMethod() | setMethod(PaymentMethod method) |
| `WalletPayment` | [`WalletInstrumentWalletNode`](../../doc/models/wallet-instrument-wallet-node.md) | Required | Wallet token that was used in the payment. | WalletInstrumentWalletNode getWalletPayment() | setWalletPayment(WalletInstrumentWalletNode walletPayment) |
| `BillingAddress` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. | PostalAddress getBillingAddress() | setBillingAddress(PostalAddress billingAddress) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardScheme;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.WalletInstrumentWalletNode;
import app.cellpoint.us.api.payments.models.WalletPaymentInstrument;
import app.cellpoint.us.api.payments.models.WalletType;
import java.io.IOException;

WalletPaymentInstrument walletPaymentInstrument = new WalletPaymentInstrument.Builder(
    PaymentMethod.CARD,
    new WalletInstrumentWalletNode.Builder(
        WalletType.APPLE_PAY,
        "ctk_abc123def4568dj3h27sa9"
    )
    .scheme(CardScheme.VISA)
    .displayName("Visa 4242")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new PostalAddress.Builder(
        "1600 Amphitheatre Pkwy",
        "94043",
        "US"
    )
    .streetAddress2("Apt 200")
    .officeBoxNumber("P.O. Box 37")
    .locality("Mountain View")
    .region("CA")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

