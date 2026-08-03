
# Authorization Payment Instrument

The payment instrument to be used for the authorization.

## Class Name

`AuthorizationPaymentInstrument`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`CardPaymentInstrument`](../../../doc/models/card-payment-instrument.md) | AuthorizationPaymentInstrument.fromCardPaymentInstrument(CardPaymentInstrument cardPaymentInstrument) |
| [`ApplePayPaymentInstrument`](../../../doc/models/apple-pay-payment-instrument.md) | AuthorizationPaymentInstrument.fromApplePayPaymentInstrument(ApplePayPaymentInstrument applePayPaymentInstrument) |
| [`PayPalPaymentInstrument`](../../../doc/models/pay-pal-payment-instrument.md) | AuthorizationPaymentInstrument.fromPayPalPaymentInstrument(PayPalPaymentInstrument payPalPaymentInstrument) |
| [`VoucherPaymentInstrument`](../../../doc/models/voucher-payment-instrument.md) | AuthorizationPaymentInstrument.fromVoucherPaymentInstrument(VoucherPaymentInstrument voucherPaymentInstrument) |
| [`WalletPaymentInstrument`](../../../doc/models/wallet-payment-instrument.md) | AuthorizationPaymentInstrument.fromWalletPaymentInstrument(WalletPaymentInstrument walletPaymentInstrument) |
| [`UpliftPaymentInstrument`](../../../doc/models/uplift-payment-instrument.md) | AuthorizationPaymentInstrument.fromUpliftPaymentInstrument(UpliftPaymentInstrument upliftPaymentInstrument) |

## CardPaymentInstrument

### Initialization Code

#### Example

```java
AuthorizationPaymentInstrument.fromCardPaymentInstrument(
        new CardPaymentInstrument.Builder(
            PaymentMethod.CARD,
            new CardInstrumentCardNode.Builder(
                "ctk_abc123def4567637823727"
            )
            .scheme(ApiHelper.deserialize("\"VISA\""))
            .cardholderFullName("John Doe")
            .maskedNumber("************1111")
            .displayName("Visa 1111")
            .build(),
            new PostalAddress.Builder(
                "123 Main Street",
                "94107",
                "US"
            )
            .locality("San Francisco")
            .region("CA")
            .build(),
            new Phone.Builder(
                "5555555555",
                "+1"
            )
            .build()
        )
        .build()
    )
```

## ApplePayPaymentInstrument

### Initialization Code

#### Example

```java
AuthorizationPaymentInstrument.fromApplePayPaymentInstrument(
        new ApplePayPaymentInstrument.Builder(
            PaymentMethod.APPLE_PAY,
            new ApplePayInstrumentApplePayNode.Builder(
                "ctk_abc123def4567637823727"
            )
            .scheme(CardScheme.VISA)
            .displayName("Visa 4242")
            .build(),
            new PostalAddress.Builder(
                "123 Main St",
                "12345",
                "US"
            )
            .locality("Anytown")
            .region("CA")
            .build()
        )
        .build()
    )
```

## PayPalPaymentInstrument

### Initialization Code

#### Example

```java
AuthorizationPaymentInstrument.fromPayPalPaymentInstrument(
        new PayPalPaymentInstrument.Builder(
            PaymentMethod.PAYPAL
        )
        .build()
    )
```

## VoucherPaymentInstrument

### Initialization Code

#### Example

```java
AuthorizationPaymentInstrument.fromVoucherPaymentInstrument(
        new VoucherPaymentInstrument.Builder(
            PaymentMethod.VOUCHER,
            "vch_abc123def456",
            VoucherIssuer.SWAV_PAYMENT_GATEWAY
        )
        .number("1100000000000001")
        .type(VoucherType.VTC)
        .owner(new Owner.Builder(
                "Jane",
                "Doe"
            )
            .build())
        .amount(new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build())
        .isValid(true)
        .build()
    )
```

## WalletPaymentInstrument

### Initialization Code

#### Example

```java
AuthorizationPaymentInstrument.fromWalletPaymentInstrument(
        new WalletPaymentInstrument.Builder(
            PaymentMethod.CARD,
            new WalletInstrumentWalletNode.Builder(
                WalletType.APPLE_PAY,
                "ctk_abc123def4568dj3h27sa9"
            )
            .scheme(CardScheme.VISA)
            .displayName("Visa 4242")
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
            .build()
        )
        .build()
    )
```

## UpliftPaymentInstrument

### Initialization Code

#### Example

```java
AuthorizationPaymentInstrument.fromUpliftPaymentInstrument(
        new UpliftPaymentInstrument.Builder(
            Method.UPLIFT,
            "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6"
        )
        .build()
    )
```

