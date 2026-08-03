
# Payment Data Header

Payment data header for EC token, RSA is not supported

*This model accepts additional fields of type Object.*

## Structure

`PaymentDataHeader`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PublicKeyHash` | `String` | Required | Hash of the X.509 encoded public key bytes of the merchant’s certificate.<br><br>**Constraints**: *Minimum Length*: `1` | String getPublicKeyHash() | setPublicKeyHash(String publicKeyHash) |
| `EphemeralPublicKey` | `String` | Required | X.509 encoded key bytes, Base64 encoded as a string.<br><br>**Constraints**: *Minimum Length*: `1` | String getEphemeralPublicKey() | setEphemeralPublicKey(String ephemeralPublicKey) |
| `TransactionId` | `String` | Required | Transaction identifier, generated on the client device.<br><br>**Constraints**: *Minimum Length*: `1` | String getTransactionId() | setTransactionId(String transactionId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.models.PaymentDataHeader;
import java.io.IOException;

PaymentDataHeader paymentDataHeader = new PaymentDataHeader.Builder(
    "UJbYfNz7V3JxPPr513ktdJPLhD0mJo13V6XyUXcuyJc=",
    "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEHmpf/DsfnXuzaAW+uz7cKWPlU+sMqlOz12ApXHtcWbViR/P8AgudvJtHL1gb7y/TpHZfXxfknnAIT5zlC3SqBA==",
    "f69ad1faf5c79def970ef8bfed4cbbf6c95e69a4d2818eec813c99ce8a28d507"
)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

