
# Fulfilled Line Item

Represents a line item that has been fulfilled.

## Class Name

`FulfilledLineItem`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`FulfilledActivity`](../../../doc/models/fulfilled-activity.md) | FulfilledLineItem.fromFulfilledActivity(FulfilledActivity fulfilledActivity) |
| [`FulfilledAirlineAncillary`](../../../doc/models/fulfilled-airline-ancillary.md) | FulfilledLineItem.fromFulfilledAirlineAncillary(FulfilledAirlineAncillary fulfilledAirlineAncillary) |
| [`FulfilledAirlineFare`](../../../doc/models/fulfilled-airline-fare.md) | FulfilledLineItem.fromFulfilledAirlineFare(FulfilledAirlineFare fulfilledAirlineFare) |
| [`FulfilledAutoRental`](../../../doc/models/fulfilled-auto-rental.md) | FulfilledLineItem.fromFulfilledAutoRental(FulfilledAutoRental fulfilledAutoRental) |
| [`FulfilledBundle`](../../../doc/models/fulfilled-bundle.md) | FulfilledLineItem.fromFulfilledBundle(FulfilledBundle fulfilledBundle) |
| [`FulfilledDiscount`](../../../doc/models/fulfilled-discount.md) | FulfilledLineItem.fromFulfilledDiscount(FulfilledDiscount fulfilledDiscount) |
| [`FulfilledLodgingReservation`](../../../doc/models/fulfilled-lodging-reservation.md) | FulfilledLineItem.fromFulfilledLodgingReservation(FulfilledLodgingReservation fulfilledLodgingReservation) |
| [`FulfilledProduct`](../../../doc/models/fulfilled-product.md) | FulfilledLineItem.fromFulfilledProduct(FulfilledProduct fulfilledProduct) |

## FulfilledActivity

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledActivity(
        new FulfilledActivity.Builder(
            Type.ACTIVITY,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "SKU-001",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                101L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledAirlineAncillary

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledAirlineAncillary(
        new FulfilledAirlineAncillary.Builder(
            Type2.AIRLINE_ANCILLARY,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "SKU-001",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                101L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledAirlineFare

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledAirlineFare(
        new FulfilledAirlineFare.Builder(
            Type1.AIRLINE_FARE,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "SKU-001",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                101L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledAutoRental

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledAutoRental(
        new FulfilledAutoRental.Builder(
            Type3.AUTO_RENTAL,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "SKU-001",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                101L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledBundle

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledBundle(
        new FulfilledBundle.Builder(
            Type12.BUNDLE,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "SKU-001",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                101L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledDiscount

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledDiscount(
        new FulfilledDiscount.Builder(
            Type9.DISCOUNT,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "DISCOUNT100",
            new NonPositiveAmount.Builder(
                "USD",
                -101L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledLodgingReservation

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledLodgingReservation(
        new FulfilledLodgingReservation.Builder(
            Type10.LODGING_RESERVATION,
            FulfillmentStatus.PARTIAL,
            "Flight & Hotel Package",
            "SKU-001",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                101L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## FulfilledProduct

### Initialization Code

#### Example

```java
FulfilledLineItem.fromFulfilledProduct(
        new FulfilledProduct.Builder(
            Type11.PRODUCT,
            FulfillmentStatus.FULFILLED,
            "Deluxe Widget",
            "SKU-123",
            1,
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build(),
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build()
        )
        .fulfilledPrice(new Amount.Builder(
                "USD",
                10000L
            )
            .build())
        .build()
    )
```

