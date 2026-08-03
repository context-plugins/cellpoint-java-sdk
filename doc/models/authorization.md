
# Authorization

Contains the authorization request object.

*This model accepts additional fields of type Object.*

## Structure

`Authorization`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentInstrument` | [`AuthorizationPaymentInstrument`](../../doc/models/containers/authorization-payment-instrument.md) | Required | The payment instrument to be used for the authorization. | AuthorizationPaymentInstrument getPaymentInstrument() | setPaymentInstrument(AuthorizationPaymentInstrument paymentInstrument) |
| `Amount` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Optional | Amount to be authorized related to the order, if it's null, the order's total amount will be authorized, if it's bigger than the order's total amount, no authorization will happen | NonNegativeAmount getAmount() | setAmount(NonNegativeAmount amount) |
| `HasAcceptedTermsAndConditions` | `boolean` | Required | Whether the Terms and Conditions have been accepted.<br>Before the order can transition to a PAID state, the terms and conditions must be accepted.<br>Each payment can mark itself as accepting those terms, but if the payments weren't marked so,<br>an additional call to this `confirm-payments` operation in `Orders` would be required after all the payments have been made.<br>The first payment to accept the terms and conditions accepts it for all further payments for the same order.<br>Further requests to accept the terms and conditions do nothing. | boolean getHasAcceptedTermsAndConditions() | setHasAcceptedTermsAndConditions(boolean hasAcceptedTermsAndConditions) |
| `Custom` | `Map<String, String>` | Optional | Custom data to attach to the authorization for tracking and analytical reasons by a merchant.<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. | Map<String, String> getCustom() | setCustom(Map<String, String> custom) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.Authorization;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.containers.AuthorizationPaymentInstrument;
import java.io.IOException;
import java.util.LinkedHashMap;

Authorization authorization = new Authorization.Builder(
    AuthorizationPaymentInstrument.fromCardPaymentInstrument(
        new CardPaymentInstrument.Builder(
            PaymentMethod.CARD,
            new CardInstrumentCardNode.Builder(
                "ctk_1234567890123456jhdg35"
            )
            .scheme(ApiHelper.deserialize("\"VISA\""))
            .cardholderFullName("Jane Doe")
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
        .build()
    ),
    true
)
.amount(new NonNegativeAmount.Builder(
        "USD",
        1000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.custom(new LinkedHashMap<String, String>() {{
        put("property1", "value1");
    }})
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

