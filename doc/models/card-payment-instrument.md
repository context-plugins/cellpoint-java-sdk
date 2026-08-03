
# Card Payment Instrument

The card payment instrument.

*This model accepts additional fields of type Object.*

## Structure

`CardPaymentInstrument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. | PaymentMethod getMethod() | setMethod(PaymentMethod method) |
| `Card` | [`CardInstrumentCardNode`](../../doc/models/card-instrument-card-node.md) | Required | Card that was used in the payment. | CardInstrumentCardNode getCard() | setCard(CardInstrumentCardNode card) |
| `BillingAddress` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. | PostalAddress getBillingAddress() | setBillingAddress(PostalAddress billingAddress) |
| `Phone` | [`Phone`](../../doc/models/phone.md) | Required | Telephone number. | Phone getPhone() | setPhone(Phone phone) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import java.io.IOException;

CardPaymentInstrument cardPaymentInstrument = new CardPaymentInstrument.Builder(
    PaymentMethod.CARD,
    new CardInstrumentCardNode.Builder(
        "ctk_abc123def4567637823727"
    )
    .scheme(ApiHelper.deserialize("\"VISA\""))
    .cardholderFullName("John Doe")
    .maskedNumber("************1111")
    .displayName("Visa 1111")
    .fundingType(FundingType.CREDIT)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new PostalAddress.Builder(
        "123 Main Street",
        "94107",
        "US"
    )
    .streetAddress2("streetAddress26")
    .officeBoxNumber("officeBoxNumber6")
    .locality("San Francisco")
    .region("CA")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    new Phone.Builder(
        "5555555555",
        "+1"
    )
    .isPhoneVerified(false)
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build()
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

