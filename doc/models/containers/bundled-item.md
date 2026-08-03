
# Bundled Item

Represents a line item that is part of a bundle.

## Class Name

`BundledItem`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`BundledProduct`](../../../doc/models/bundled-product.md) | BundledItem.fromBundledProduct(BundledProduct bundledProduct) |
| [`BundledActivity`](../../../doc/models/bundled-activity.md) | BundledItem.fromBundledActivity(BundledActivity bundledActivity) |
| [`BundledAirlineAncillary`](../../../doc/models/bundled-airline-ancillary.md) | BundledItem.fromBundledAirlineAncillary(BundledAirlineAncillary bundledAirlineAncillary) |
| [`BundledAirlineFare`](../../../doc/models/bundled-airline-fare.md) | BundledItem.fromBundledAirlineFare(BundledAirlineFare bundledAirlineFare) |
| [`BundledAutoRental`](../../../doc/models/bundled-auto-rental.md) | BundledItem.fromBundledAutoRental(BundledAutoRental bundledAutoRental) |
| [`BundledDiscount`](../../../doc/models/bundled-discount.md) | BundledItem.fromBundledDiscount(BundledDiscount bundledDiscount) |
| [`BundledLodgingReservation`](../../../doc/models/bundled-lodging-reservation.md) | BundledItem.fromBundledLodgingReservation(BundledLodgingReservation bundledLodgingReservation) |

## BundledProduct

### Initialization Code

#### Example

```java
BundledItem.fromBundledProduct(
        new BundledProduct.Builder(
            Type11.PRODUCT,
            "Hotel Reservation",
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
        .build()
    )
```

## BundledActivity

### Initialization Code

#### Example

```java
BundledItem.fromBundledActivity(
        new BundledActivity.Builder(
            Type.ACTIVITY,
            "Hotel Reservation",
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
            .build(),
            DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00")
        )
        .language("en")
        .activityType("Theater")
        .supplierName("ACME")
        .build()
    )
```

## BundledAirlineAncillary

### Initialization Code

#### Example

```java
BundledItem.fromBundledAirlineAncillary(
        new BundledAirlineAncillary.Builder(
            Type2.AIRLINE_ANCILLARY,
            "Hotel Reservation",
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
            .build(),
            "PNR001",
            new AncillaryDetails.Builder(
                "0MJ",
                "BG",
                "CY"
            )
            .rficCode("A")
            .descriptions(new LinkedHashMap<String, String>() {{
                    put("10", "Up to 22 lb/10 kg");
                    put("80", "Between 80 li/201 lcm and 109 li/277 lcm");
                }})
            .build()
        )
        .passengerId("7d71c9eb-723f-4f30-8da8-54374bd01b00")
        .travelLegId("ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00")
        .build()
    )
```

## BundledAirlineFare

### Initialization Code

#### Example

```java
BundledItem.fromBundledAirlineFare(
        new BundledAirlineFare.Builder(
            Type1.AIRLINE_FARE,
            "Hotel Reservation",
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
            .build(),
            "PNR001",
            "Example Airlines",
            Arrays.asList(
                "fareBasisCodes6",
                "fareBasisCodes7"
            ),
            ItineraryType.ONE_WAY
        )
        .journeySegment(JourneySegment.OUTBOUND)
        .passengerTypeCode("ADT")
        .build()
    )
```

## BundledAutoRental

### Initialization Code

#### Example

```java
BundledItem.fromBundledAutoRental(
        new BundledAutoRental.Builder(
            Type3.AUTO_RENTAL,
            "Hotel Reservation",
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
            .build(),
            "REF001"
        )
        .build()
    )
```

## BundledDiscount

### Initialization Code

#### Example

```java
BundledItem.fromBundledDiscount(
        new BundledDiscount.Builder(
            Type9.DISCOUNT,
            "Hotel Reservation",
            "DISCOUNT100",
            new NonPositiveAmount.Builder(
                "USD",
                -101L
            )
            .build()
        )
        .build()
    )
```

## BundledLodgingReservation

### Initialization Code

#### Example

```java
BundledItem.fromBundledLodgingReservation(
        new BundledLodgingReservation.Builder(
            Type10.LODGING_RESERVATION,
            "Hotel Reservation",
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
            .build(),
            "REF001"
        )
        .build()
    )
```

