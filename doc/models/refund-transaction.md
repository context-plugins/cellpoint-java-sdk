
# Refund Transaction

A Refund Transaction is a transaction that is used to refund funds to a customer.

*This model accepts additional fields of type Object.*

## Structure

`RefundTransaction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Id` | `String` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` | String getId() | setId(String id) |
| `OrderId` | `String` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` | String getOrderId() | setOrderId(String orderId) |
| `Type` | [`Type17`](../../doc/models/type-17.md) | Required | Discriminator used to identify the type of transaction. | Type17 getType() | setType(Type17 type) |
| `Failure` | [`TransactionFailure`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. | TransactionFailure getFailure() | setFailure(TransactionFailure failure) |
| `CreatedAt` | `LocalDateTime` | Optional, Read-only | When the transaction was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `PaymentProcessor` | [`PaymentProcessor`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. | PaymentProcessor getPaymentProcessor() | setPaymentProcessor(PaymentProcessor paymentProcessor) |
| `Reason` | [`RefundReason`](../../doc/models/refund-reason.md) | Optional | Optional merchant-defined reason for the refund. | RefundReason getReason() | setReason(RefundReason reason) |
| `Status` | [`RefundStatus`](../../doc/models/refund-status.md) | Required | Status of the refund. | RefundStatus getStatus() | setStatus(RefundStatus status) |
| `ProcessedAt` | `LocalDateTime` | Optional, Read-only | When the refund was last processed.<br>A refund can be processed multiple times if it fails initially.<br>Note: this is different from `refundedAt` which is when the refund was successfully completed,<br>whereas `processedAt` is when refund processing started. | LocalDateTime getProcessedAt() | setProcessedAt(LocalDateTime processedAt) |
| `RefundedAt` | `LocalDateTime` | Optional, Read-only | When the refund was successfully completed. | LocalDateTime getRefundedAt() | setRefundedAt(LocalDateTime refundedAt) |
| `RefundType` | [`RefundType`](../../doc/models/refund-type.md) | Required | Type of refund to do, either partial or full. The actual refund however can be for any amount regardless of this type.<br>The reason being that there may be fees so the refund can be full even though some amount is kept. | RefundType getRefundType() | setRefundType(RefundType refundType) |
| `RefundMethod` | [`RefundMethod`](../../doc/models/refund-method.md) | Required | Method of refunding the payment. | RefundMethod getRefundMethod() | setRefundMethod(RefundMethod refundMethod) |
| `Amount` | [`RefundTransactionAmount`](../../doc/models/refund-transaction-amount.md) | Required | Amount that was attempted. | RefundTransactionAmount getAmount() | setAmount(RefundTransactionAmount amount) |
| `OriginalPaymentTransactions` | [`List<RelatedPayment>`](../../doc/models/related-payment.md) | Required | Payment transaction(s) that are being refunded.<br><br>This will often only be a single transaction,<br>but there are situations depending on merchant configuration<br>where a single refund will be against multiple payments.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* | List<RelatedPayment> getOriginalPaymentTransactions() | setOriginalPaymentTransactions(List<RelatedPayment> originalPaymentTransactions) |
| `RefundingPaymentInstrument` | [`PaymentInstrument`](../../doc/models/containers/payment-instrument.md) | Required | The payment instrument that is being used in the transaction. | PaymentInstrument getRefundingPaymentInstrument() | setRefundingPaymentInstrument(PaymentInstrument refundingPaymentInstrument) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.CardInstrumentCardNode;
import app.cellpoint.us.api.payments.models.CardPaymentInstrument;
import app.cellpoint.us.api.payments.models.FailureCategory;
import app.cellpoint.us.api.payments.models.FailureModule;
import app.cellpoint.us.api.payments.models.FundingType;
import app.cellpoint.us.api.payments.models.NonNegativeAmount;
import app.cellpoint.us.api.payments.models.PaymentMethod;
import app.cellpoint.us.api.payments.models.PaymentProcessor;
import app.cellpoint.us.api.payments.models.PaymentTransactionRefundedAmount;
import app.cellpoint.us.api.payments.models.Phone;
import app.cellpoint.us.api.payments.models.PostalAddress;
import app.cellpoint.us.api.payments.models.RefundMethod;
import app.cellpoint.us.api.payments.models.RefundReason;
import app.cellpoint.us.api.payments.models.RefundStatus;
import app.cellpoint.us.api.payments.models.RefundTransaction;
import app.cellpoint.us.api.payments.models.RefundTransactionAmount;
import app.cellpoint.us.api.payments.models.RefundType;
import app.cellpoint.us.api.payments.models.RelatedPayment;
import app.cellpoint.us.api.payments.models.TransactionFailure;
import app.cellpoint.us.api.payments.models.Type17;
import app.cellpoint.us.api.payments.models.containers.PaymentInstrument;
import java.io.IOException;
import java.util.Arrays;

RefundTransaction refundTransaction = new RefundTransaction.Builder(
    "pay_s5raFzPCU3yqlVJiTcI7FN",
    Type17.PAYMENT,
    RefundStatus.REFUNDED,
    RefundType.FULL,
    RefundMethod.ORIGINAL_PAYMENT_METHOD,
    new RefundTransactionAmount.Builder(
        "USD",
        1000L
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build(),
    Arrays.asList(
        new RelatedPayment.Builder(
            "pay_abc123kjhg76asdfgewjhg",
            new PaymentTransactionRefundedAmount.Builder(
                "USD",
                10000L
            )
            .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
            .build()
        )
        .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
        .build()
    ),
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
.reason(new RefundReason.Builder(
        "code2",
        "description4"
    )
    .additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
    .build())
.processedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.refundedAt(DateTimeHelper.fromRfc8601DateTime("2019-08-24T14:15:22Z"))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

