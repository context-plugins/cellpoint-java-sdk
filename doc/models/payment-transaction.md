
# Payment Transaction

A Payment Transaction is a transaction that is processed by a payment processor.

*This model accepts additional fields of type Object.*

## Structure

`PaymentTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `OrderId` | `String` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `Type` | [`Type17`](../../doc/models/type-17.md) | Required | Discriminator used to identify the type of transaction. | Type17 getType() | setType(Type17 type) |
| `Failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. | TransactionFailure getFailure() | setFailure(TransactionFailure failure) |
| `CreatedAt` | `LocalDateTime` | Optional, Read-only | When the transaction was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `PaymentProcessor` | [`PaymentProcessor`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. | PaymentProcessor getPaymentProcessor() | setPaymentProcessor(PaymentProcessor paymentProcessor) |
| `Status` | [`PaymentStatus`](../../doc/models/payment-status.md) | Required | States that a transaction can be in.<br><br><table><br>  <thead><br>    <tr><br>      <th>Status</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>AUTHORIZED</td><br>      <td>A transaction has been fully authorized and the funds are being held.</td><br>    </tr><br>    <tr><br>      <td>AUTHORIZE_FAILED</td><br>      <td>Authorization has failed. No funds are being held.</td><br>    </tr><br>    <tr><br>      <td>AUTHORIZE_INITIATED</td><br>      <td>A payment authorization has been initiated with CellPoint Digital.</td><br>    </tr><br>    <tr><br>      <td>CANCELED</td><br>      <td>Authorization has been canceled and no funds are being held anymore.</td><br>    </tr><br>    <tr><br>      <td>CANCELLATION_FAILED</td><br>      <td>Cancellation has failed. Funds are still held as part of the authorization.</td><br>    </tr><br>    <tr><br>      <td>CANCELLATION_INITIATED</td><br>      <td>Cancellation of funds have been initiated and is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CAPTURED</td><br>      <td><br>        Authorized transaction that has been fully captured.<br>        Depending on how settlement is done by payment processor, funds have been moved from buyer's account to merchant's account.<br>      </td><br>    </tr><br>    <tr><br>      <td>CAPTURE_FAILED</td><br>      <td>Capture has failed. Funds are still held as part of the authorization, but have not moved.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_INITIATED</td><br>      <td>Capture has been initiated, but is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_PENDING</td><br>      <td>Authorization has already happened, and the transaction has now been marked as pending for capture. Capture will take place automatically as per configured schedule.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_BATCHED</td><br>      <td>Authorization has already happened, and the transaction has been sent for capturing in a batch. Capture will finally take place automatically as per configured schedule.</td><br>    </tr><br>    <tr><br>      <td>PARTIALLY_CANCELED</td><br>      <td>Authorized transaction is partially canceled<td><br>    </tr><br>    <tr><br>      <td>PARTIALLY_CAPTURED</td><br>      <td>Authorized transaction is partially captured<td><br>    </tr><br>    <tr><br>      <td>PENDING_ACTION_COMPLETION</td><br>      <td>The transaction is in a state where an action has been initiated, but is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CLOSED</td><br>      <td>The transaction that has previously failed has been closed to avoid its stagnation in review pools.</td><br>    </tr><br>  </tbody><br></table><br> | PaymentStatus getStatus() | setStatus(PaymentStatus status) |
| `AuthorizedAt` | `LocalDateTime` | Optional, Read-only | When the transaction was authorized. | LocalDateTime getAuthorizedAt() | setAuthorizedAt(LocalDateTime authorizedAt) |
| `CapturedAt` | `LocalDateTime` | Optional, Read-only | When the transaction's funds were captured.<br>If multiple captures have happened, this is the latest capture. | LocalDateTime getCapturedAt() | setCapturedAt(LocalDateTime capturedAt) |
| `CanceledAt` | `LocalDateTime` | Optional, Read-only | When the transaction's authorization was canceled. | LocalDateTime getCanceledAt() | setCanceledAt(LocalDateTime canceledAt) |
| `Refunds` | [`List<RelatedRefund>`](../../doc/models/related-refund.md) | Optional | List of refund transaction(s) that have happened for this payment.<br><br>**Constraints**: *Unique Items Required* | List<RelatedRefund> getRefunds() | setRefunds(List<RelatedRefund> refunds) |
| `HasFailedOver` | `Boolean` | Optional | If the transaction had to failover to a different payment processor.<br>List of failover failures can be found in `failovers` property. | Boolean getHasFailedOver() | setHasFailedOver(Boolean hasFailedOver) |
| `Failovers` | [`List<Failover>`](../../doc/models/failover.md) | Optional | - | List<Failover> getFailovers() | setFailovers(List<Failover> failovers) |
| `PendingAuthorizeAmount` | [`PaymentTransactionPendingAuthorizeAmount`](../../doc/models/payment-transaction-pending-authorize-amount.md) | Optional | If `status` is `AUTHORIZE_INITIATED` this is the amount that will be attempted to be authorized. | PaymentTransactionPendingAuthorizeAmount getPendingAuthorizeAmount() | setPendingAuthorizeAmount(PaymentTransactionPendingAuthorizeAmount pendingAuthorizeAmount) |
| `AuthorizedAmount` | [`PaymentTransactionAuthorizedAmount`](../../doc/models/payment-transaction-authorized-amount.md) | Optional | Amount that was authorized on the transaction. | PaymentTransactionAuthorizedAmount getAuthorizedAmount() | setAuthorizedAmount(PaymentTransactionAuthorizedAmount authorizedAmount) |
| `PendingCaptureAmount` | [`PaymentTransactionPendingCaptureAmount`](../../doc/models/payment-transaction-pending-capture-amount.md) | Optional | If `status` is `CAPTURE_PENDING`, this will be the amount that will be captured. | PaymentTransactionPendingCaptureAmount getPendingCaptureAmount() | setPendingCaptureAmount(PaymentTransactionPendingCaptureAmount pendingCaptureAmount) |
| `CapturedAmount` | [`PaymentTransactionCapturedAmount`](../../doc/models/payment-transaction-captured-amount.md) | Optional | Amount captured from an authorised transaction. | PaymentTransactionCapturedAmount getCapturedAmount() | setCapturedAmount(PaymentTransactionCapturedAmount capturedAmount) |
| `RefundedAmount` | [`PaymentTransactionRefundedAmount`](../../doc/models/payment-transaction-refunded-amount.md) | Optional | Amount refunded from a captured transaction. | PaymentTransactionRefundedAmount getRefundedAmount() | setRefundedAmount(PaymentTransactionRefundedAmount refundedAmount) |
| `PendingCancelAmount` | [`PaymentTransactionPendingCancelAmount`](../../doc/models/payment-transaction-pending-cancel-amount.md) | Optional | During the cancellation process this will be the amount that will be canceled. | PaymentTransactionPendingCancelAmount getPendingCancelAmount() | setPendingCancelAmount(PaymentTransactionPendingCancelAmount pendingCancelAmount) |
| `CanceledAmount` | [`PaymentTransactionCanceledAmount`](../../doc/models/payment-transaction-canceled-amount.md) | Optional | Amount canceled from an authorized transaction. | PaymentTransactionCanceledAmount getCanceledAmount() | setCanceledAmount(PaymentTransactionCanceledAmount canceledAmount) |
| `ProcessingFee` | [`PaymentTransactionProcessingFee`](../../doc/models/payment-transaction-processing-fee.md) | Optional | If there is a fee for using the payment method (i.e. $5 fee for using ACH), that should be included here. | PaymentTransactionProcessingFee getProcessingFee() | setProcessingFee(PaymentTransactionProcessingFee processingFee) |
| `PaymentInstrument` | [`PaymentInstrument`](../../doc/models/containers/payment-instrument.md) | Required | The payment instrument that is being used in the transaction. | PaymentInstrument getPaymentInstrument() | setPaymentInstrument(PaymentInstrument paymentInstrument) |
| `AuthorizationGroupId` | `String` | Optional | Authorization group ID that this transaction belongs to. | String getAuthorizationGroupId() | setAuthorizationGroupId(String authorizationGroupId) |
| `AddressVerificationStatus` | [`AddressVerificationStatus`](../../doc/models/address-verification-status.md) | Optional, Read-only | Address Verification Status (AVS)<br><br><table><br><thead><br>  <tr><br>    <th>AVS Status</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>MATCH</td><br>    <td>Both address or postal code match</td><br>  </tr><br>  <tr><br>    <td>PARTIAL_MATCH_POSTAL_CODE_ONLY</td><br>    <td>postal code matches but address does not</td><br>  </tr><br>  <tr><br>    <td>PARTIAL_MATCH_ADDRESS_ONLY</td><br>    <td>address matches but postal code does not</td><br>  </tr><br>  <tr><br>    <td>FAILURE</td><br>    <td>neither address or postal code match</td><br>  </tr><br>  <tr><br>    <td>UNAVAILABLE</td><br>    <td>AVS is unavailable for card/country</td><br>  </tr><br></tbody><br></table><br> | AddressVerificationStatus getAddressVerificationStatus() | setAddressVerificationStatus(AddressVerificationStatus addressVerificationStatus) |
| `SecurityCodeStatus` | [`SecurityCodeMatchStatus`](../../doc/models/security-code-match-status.md) | Optional, Read-only | Security Code Status<br><br><table><br><thead><br>  <tr><br>    <th>Security Code Status</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>MATCH</td><br>    <td>Provided Security Code matches expected value.</td><br>  </tr><br>  <tr><br>    <td>NOT_PROVIDED</td><br>    <td>Security Code not provided.</td><br>  </tr><br>  <tr><br>    <td>FAILURE</td><br>    <td>Security Code does not match expected value.</td><br>  </tr><br>  <tr><br>    <td>UNAVAILABLE</td><br>    <td>Security Code check not available.</td><br>  </tr><br></tbody><br></table><br> | SecurityCodeMatchStatus getSecurityCodeStatus() | setSecurityCodeStatus(SecurityCodeMatchStatus securityCodeStatus) |
| `FraudAssessments` | [`List<FraudAssessment>`](../../doc/models/fraud-assessment.md) | Optional | List of assessments on if the transaction is considered acceptable or not. | List<FraudAssessment> getFraudAssessments() | setFraudAssessments(List<FraudAssessment> fraudAssessments) |
| `Action` | [`Action`](../../doc/models/containers/action.md) | Optional | The action to be taken on the transaction. | Action getAction() | setAction(Action action) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.AddressVerificationStatus;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.PaymentStatus;
import app.cellpoint.us.api.payments.models.PaymentTransaction;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.SecurityCodeMatchStatus;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import java.io.IOException;

PaymentTransaction paymentTransaction = new PaymentTransaction.Builder(
    "pay_s5raFzPCU3yqlVJiTcI7FN",
    Type17.PAYMENT,
    PaymentStatus.AUTHORIZED,
    PaymentInstrument.fromCardPaymentInstrument(
        new CardPaymentInstrument.Builder(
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
        .build()
    )
)
.orderId("ord_s5raFzPCU3yqlVJiTcI7FN")
.failure(new TransactionFailure.Builder(
        FailureModule.PAYMENT_PROCESSOR,
        FailureCategory.TRANSACTION_ERROR,
        "reason8",
        "description4"
    )
    .attemptedAmount(new NonNegativeAmount.Builder(
            "currency2",
            82L
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build())
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.createdAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.paymentProcessor(new PaymentProcessor.Builder(
        "name8"
    )
    .mid("mid8")
    .externalTransactionId("externalTransactionId8")
    .authorizationCode("authorizationCode4")
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.authorizedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.capturedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.canceledAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.hasFailedOver(true)
.authorizationGroupId("INSURANCE")
.addressVerificationStatus(AddressVerificationStatus.MATCH)
.securityCodeStatus(SecurityCodeMatchStatus.MATCH)
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

