
# Line Item

Represents a line item that is part of a bundle.

## Class Name

`LineItem`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`Product`](../../../doc/models/product.md) | LineItem.fromProduct(Product product) |
| [`Activity`](../../../doc/models/activity.md) | LineItem.fromActivity(Activity activity) |
| [`AirlineFare`](../../../doc/models/airline-fare.md) | LineItem.fromAirlineFare(AirlineFare airlineFare) |
| [`AirlineAncillary`](../../../doc/models/airline-ancillary.md) | LineItem.fromAirlineAncillary(AirlineAncillary airlineAncillary) |
| [`AutoRental`](../../../doc/models/auto-rental.md) | LineItem.fromAutoRental(AutoRental autoRental) |
| [`Bundle`](../../../doc/models/bundle.md) | LineItem.fromBundle(Bundle bundle) |
| [`Discount`](../../../doc/models/discount.md) | LineItem.fromDiscount(Discount discount) |
| [`LodgingReservation`](../../../doc/models/lodging-reservation.md) | LineItem.fromLodgingReservation(LodgingReservation lodgingReservation) |

## Product

### Initialization Code

#### Example

```java
LineItem.fromProduct(
        new Product.Builder(
            Type11.PRODUCT,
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

## Activity

### Initialization Code

#### Example

```java
LineItem.fromActivity(
        new Activity.Builder(
            Type.ACTIVITY,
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
            .build(),
            DateTimeHelper.fromRfc8601DateTime("2024-11-15T12:13:14.100+01:00")
        )
        .authorizationGroupId("PACKAGE")
        .language("en")
        .activityType("Theater")
        .supplierName("ACME")
        .build()
    )
```

## AirlineFare

### Initialization Code

#### Example

```java
LineItem.fromAirlineFare(
        new AirlineFare.Builder(
            Type1.AIRLINE_FARE,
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
            .build(),
            "PNR001",
            "Example Airlines",
            Arrays.asList(
                "fareBasisCodes4",
                "fareBasisCodes5"
            ),
            ItineraryType.ONE_WAY
        )
        .authorizationGroupId("PACKAGE")
        .journeySegment(JourneySegment.OUTBOUND)
        .passengerTypeCode("ADT")
        .build()
    )
```

## AirlineAncillary

### Initialization Code

#### Example

```java
LineItem.fromAirlineAncillary(
        new AirlineAncillary.Builder(
            Type2.AIRLINE_ANCILLARY,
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
        .authorizationGroupId("PACKAGE")
        .passengerId("7d71c9eb-723f-4f30-8da8-54374bd01b00")
        .travelLegId("ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00")
        .build()
    )
```

## AutoRental

### Initialization Code

#### Example

```java
LineItem.fromAutoRental(
        new AutoRental.Builder(
            Type3.AUTO_RENTAL,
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
            .build(),
            "REF001"
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## Bundle

### Initialization Code

#### Example

```java
LineItem.fromBundle(
        new Bundle.Builder(
            Type12.BUNDLE,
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
            .build(),
            Arrays.asList(
                BundledItem.fromBundledProduct(
                    new BundledProduct.Builder(
                        Type11.PRODUCT,
                        "title2",
                        "sku2",
                        152,
                        new NonNegativeAmount.Builder(
                            "currency6",
                            100L
                        )
                        .build(),
                        null
                    )
                    .build()
                )
            )
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

## Discount

### Initialization Code

#### Example

```java
LineItem.fromDiscount(
        new Discount.Builder(
            Type9.DISCOUNT,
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

## LodgingReservation

### Initialization Code

#### Example

```java
LineItem.fromLodgingReservation(
        new LodgingReservation.Builder(
            Type10.LODGING_RESERVATION,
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
            .build(),
            "REF001"
        )
        .authorizationGroupId("PACKAGE")
        .build()
    )
```

