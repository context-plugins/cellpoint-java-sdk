# Orders

Manages Orders created for Buyers to purchase.

```java
OrdersApi ordersApi = client.getOrdersApi();
```

## Class Name

`OrdersApi`

## Methods

* [Create-Order](../../doc/controllers/orders.md#create-order)
* [Get-Order-by-Id](../../doc/controllers/orders.md#get-order-by-id)
* [Get-Order-Summary-by-Id](../../doc/controllers/orders.md#get-order-summary-by-id)
* [Orders-Transactions](../../doc/controllers/orders.md#orders-transactions)
* [Fulfill-Order](../../doc/controllers/orders.md#fulfill-order)
* [Confirm-Payments](../../doc/controllers/orders.md#confirm-payments)
* [Create-Fingerprint](../../doc/controllers/orders.md#create-fingerprint)
* [Create-Connected-Order](../../doc/controllers/orders.md#create-connected-order)
* [Refund-Order-Group](../../doc/controllers/orders.md#refund-order-group)


# Create-Order

Creates a new order.

```java
CompletableFuture<ApiResponse<OrderCore>> createOrderAsync(
    final UUID idempotencyKey,
    final Order body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Order`](../../doc/models/order.md) | Body, Optional | Order request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`OrderCore`](../../doc/models/order-core.md).

## Related Callbacks

| Name | Description |
|  --- | --- |
| [Completion](../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## Example Usage

```java
Order body = new Order.Builder(
    "XAXP3JW",
    new PriceSummary.Builder(
        Arrays.asList(
            LineItem.fromBundle(
                new Bundle.Builder(
                    Type12.BUNDLE,
                    "Vacation Package",
                    "XAXP3JW",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        141896L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        138900L
                    )
                    .build(),
                    Arrays.asList(
                        BundledItem.fromBundledAirlineFare(
                            new BundledAirlineFare.Builder(
                                Type1.AIRLINE_FARE,
                                "Adult Airline Fare",
                                "airline adt fare",
                                1,
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    60196L
                                )
                                .build(),
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    60196L
                                )
                                .build(),
                                "PNR1111",
                                "SouthWest Airlines",
                                Arrays.asList(
                                    "WLN0P2H"
                                ),
                                ItineraryType.ROUND_TRIP
                            )
                            .passengerIds(Arrays.asList(
                                    "1"
                                ))
                            .passengerTypeCode("ADT")
                            .build()
                        ),
                        BundledItem.fromBundledLodgingReservation(
                            new BundledLodgingReservation.Builder(
                                Type10.LODGING_RESERVATION,
                                "Hotel Fare",
                                "hotel fare",
                                1,
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    36000L
                                )
                                .build(),
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    36000L
                                )
                                .build(),
                                "XAXP3JW"
                            )
                            .build()
                        ),
                        BundledItem.fromBundledAutoRental(
                            new BundledAutoRental.Builder(
                                Type3.AUTO_RENTAL,
                                "Auto Rental Fare",
                                "auto rental fare",
                                1,
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    45700L
                                )
                                .build(),
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    45700L
                                )
                                .build(),
                                "28088325US6"
                            )
                            .build()
                        )
                    )
                )
                .build()
            ),
            LineItem.fromActivity(
                new Activity.Builder(
                    Type.ACTIVITY,
                    "WonderWorks Orlando",
                    "XE-U5B9QQMQGDQEHP",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        6400L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        6400L
                    )
                    .build(),
                    DateTimeHelper.fromRfc8601DateTime("2023-07-08T12:13:14+01:00")
                )
                .location(new Location.Builder(
                        "US",
                        "Orlando"
                    )
                    .build())
                .supplierName("WonderWorks")
                .build()
            ),
            LineItem.fromActivity(
                new Activity.Builder(
                    Type.ACTIVITY,
                    "Sneakers Painting Class in Celebration Town",
                    "XE-UHTFQQCDGDQEHF",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        5400L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        5400L
                    )
                    .build(),
                    DateTimeHelper.fromRfc8601DateTime("2023-07-08T12:13:14+01:00")
                )
                .location(new Location.Builder(
                        "US",
                        "Orlando"
                    )
                    .build())
                .supplierName("Sneakers Painting")
                .build()
            ),
            LineItem.fromActivity(
                new Activity.Builder(
                    Type.ACTIVITY,
                    "Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch",
                    "XE-TDBUQQHMG4QQAH",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        3675L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        3675L
                    )
                    .build(),
                    DateTimeHelper.fromRfc8601DateTime("2023-07-08T12:13:14+01:00")
                )
                .location(new Location.Builder(
                        "US",
                        "Orlando"
                    )
                    .build())
                .supplierName("Airboat Inc")
                .build()
            )
        ),
        new NonNegativeAmount.Builder(
            "USD",
            169375L
        )
        .build()
    )
    .taxLines(Arrays.asList(
            new Tax.Builder(
                "Air Taxes and Fees",
                new NonNegativeAmount.Builder(
                    "USD",
                    10000L
                )
                .build()
            )
            .build()
        ))
    .build(),
    SalesChannel.IBE,
    new HppData.Builder(
        new CompletionRedirect.Builder(
            "https://merchant-site.com/payments/success",
            "https://merchant-site.com/payments/cancel",
            "https://merchant-site.com/payments/failure"
        )
        .build(),
        new TaxesAndFeesBreakdownPage.Builder(
            Arrays.asList(
                new InformationalPriceSection.Builder(
                    Arrays.asList(
                        new InformationalPriceRow.Builder(
                            "US Transportation Tax",
                            new Amount.Builder(
                                "USD",
                                1000L
                            )
                            .build()
                        )
                        .amountDescriptor("x3 Passengers")
                        .build(),
                        new InformationalPriceRow.Builder(
                            "US Security Service Fee",
                            new Amount.Builder(
                                "USD",
                                1000L
                            )
                            .build()
                        )
                        .amountDescriptor("x1 Lap Child")
                        .build()
                    ),
                    new TotalRow.Builder(
                        "Total Taxes and Fees",
                        new Amount.Builder(
                            "USD",
                            4000L
                        )
                        .build()
                    )
                    .build()
                )
                .type("AIR")
                .build()
            )
        )
        .build(),
        Arrays.asList(
            new Breadcrumb.Builder(
                "Hotel",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Flights",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Rental Car",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Review",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Travelers",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Add Ons",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Payment",
                Status.IN_PROGRESS
            )
            .build(),
            new Breadcrumb.Builder(
                "Summary",
                Status.PENDING
            )
            .build()
        )
    )
    .pageType(PageType.FULL_PAGE_REDIRECT)
    .callbackUrl("https://api.merchant-site.com/payments/cpd/callback")
    .build()
)
.buyer(new Buyer.Builder(
        false,
        "A012345678"
    )
    .name(new CompletePersonName.Builder(
            "John",
            "Smith"
        )
        .build())
    .country("US")
    .build())
.industryData(new IndustryData.Builder()
        .airlineData(Arrays.asList(
            new AirlineIndustryData.Builder(
                "PNR1111",
                ItineraryType.ROUND_TRIP,
                Arrays.asList(
                    new Passenger.Builder(
                        "DARRYL",
                        "PROSPER",
                        "1",
                        "ADT"
                    )
                    .namePrefix("Mr.")
                    .dateOfBirth(DateTimeHelper.fromSimpleDate("2000-01-01"))
                    .gender(Gender.MALE)
                    .email("JasimeHowell34241@gmail.com")
                    .phone(new Phone.Builder(
                            "1234567890",
                            "+1"
                        )
                        .build())
                    .build()
                ),
                Arrays.asList(
                    new TravelJourney.Builder(
                        JourneySegment.OUTBOUND,
                        Arrays.asList(
                            new TravelLeg.Builder(
                                "OUT-01",
                                new Airport.Builder(
                                    "US",
                                    "Dallas Love Field Airport",
                                    "DAL"
                                )
                                .build(),
                                new Airport.Builder(
                                    "US",
                                    "Orlando International Airport",
                                    "MCO"
                                )
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2023-07-08T06:35:00+01:00"),
                                DateTimeHelper.fromRfc8601DateTime("2023-07-08T10:05:00+01:00")
                            )
                            .bookingClassCode("W")
                            .serviceLevel("Economy")
                            .carrier(new Carrier.Builder(
                                    "WN",
                                    "Southwest Airlines"
                                )
                                .build())
                            .flightNumber("WN770")
                            .stopOverAllowed(false)
                            .build()
                        )
                    )
                    .build()
                )
            )
            .build()
        ))
        .build())
.build();

ordersApi.createOrderAsync(null, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "status": {
    "type": "ACTIVE"
  },
  "merchantOrderReference": "PNR01",
  "createdAt": "2019-08-24T14:15:22Z",
  "totalPrice": {
    "value": 138900,
    "currency": "USD"
  },
  "links": {
    "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Get-Order-by-Id

Retrieve a specific order

```java
CompletableFuture<ApiResponse<Order>> getOrderByIdAsync(
    final String orderId)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md) **OR** [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to retrieve<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`orders:read`

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Order`](../../doc/models/order.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";

ordersApi.getOrderByIdAsync(orderId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "merchantOrderReference": "XAXP3JW",
  "status": {
    "type": "ACTIVE"
  },
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "createdAt": "2019-08-24T14:15:22Z",
  "totalPrice": {
    "value": 138900,
    "currency": "USD"
  },
  "links": {
    "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
  },
  "priceSummary": {
    "lineItems": [
      {
        "title": "Vacation Package",
        "type": "BUNDLE",
        "sku": "XAXP3JW",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 141896
        },
        "totalPrice": {
          "currency": "USD",
          "value": 138900
        },
        "bundledItems": [
          {
            "title": "Adult Airline Fare",
            "type": "AIRLINE_FARE",
            "sku": "airline adt fare",
            "quantity": 1,
            "unitPrice": {
              "currency": "USD",
              "value": 60196
            },
            "totalPrice": {
              "currency": "USD",
              "value": 60196
            },
            "pnr": "PNR1111",
            "carrierName": "SouthWest Airlines",
            "passengerIds": [
              "1"
            ],
            "fareBasisCodes": [
              "WLN0P2H",
              "WLN0P2H"
            ],
            "itineraryType": "ROUND_TRIP",
            "passengerTypeCode": "ADT"
          },
          {
            "title": "Hotel Fare",
            "type": "LODGING_RESERVATION",
            "sku": "hotel fare",
            "quantity": 1,
            "unitPrice": {
              "currency": "USD",
              "value": 36000
            },
            "totalPrice": {
              "currency": "USD",
              "value": 36000
            },
            "bookingReference": "XAXP3JW"
          },
          {
            "title": "Auto Rental Fare",
            "type": "AUTO_RENTAL",
            "sku": "auto rental fare",
            "quantity": 1,
            "unitPrice": {
              "currency": "USD",
              "value": 45700
            },
            "totalPrice": {
              "currency": "USD",
              "value": 45700
            },
            "bookingReference": "28088325US6"
          }
        ]
      },
      {
        "title": "WonderWorks Orlando",
        "type": "ACTIVITY",
        "sku": "XE-U5B9QQMQGDQEHP",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 6400
        },
        "totalPrice": {
          "currency": "USD",
          "value": 6400
        },
        "location": {
          "country": "US",
          "name": "Orlando"
        },
        "supplierName": "WonderWorks",
        "startTime": "2023-07-08T12:13:14+01:00"
      },
      {
        "title": "Sneakers Painting Class in Celebration Town",
        "type": "ACTIVITY",
        "sku": "XE-UHTFQQCDGDQEHF",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 5400
        },
        "totalPrice": {
          "currency": "USD",
          "value": 5400
        },
        "location": {
          "country": "US",
          "name": "Orlando"
        },
        "supplierName": "Sneakers Painting",
        "startTime": "2023-07-08T12:13:14+01:00"
      },
      {
        "title": "Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch",
        "type": "ACTIVITY",
        "sku": "XE-TDBUQQHMG4QQAH",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 3675
        },
        "totalPrice": {
          "currency": "USD",
          "value": 5400
        },
        "location": {
          "country": "US",
          "name": "Orlando"
        },
        "supplierName": "Airboat Inc",
        "startTime": "2023-07-08T12:13:14+01:00"
      }
    ],
    "taxLines": [
      {
        "title": "Air Taxes and Fees",
        "price": {
          "currency": "USD",
          "value": 10000
        }
      },
      {
        "title": "Other taxes",
        "price": {
          "currency": "USD",
          "value": 5000
        }
      }
    ],
    "totalPrice": {
      "currency": "USD",
      "value": 170400
    }
  },
  "industryData": {
    "airlineData": [
      {
        "pnr": "PNR1111",
        "itineraryType": "ROUND_TRIP",
        "passengers": [
          {
            "givenName": "DARRYL",
            "familyName": "PROSPER",
            "namePrefix": "Mr.",
            "dateOfBirth": "2000-01-01",
            "gender": "MALE",
            "email": "JasimeHowell34241@gmail.com",
            "phone": {
              "phoneNumber": "1234567890",
              "phoneCountryCode": "+1"
            },
            "id": "1",
            "type": "ADT"
          }
        ],
        "itinerary": [
          {
            "journeySegment": "OUTBOUND",
            "legs": [
              {
                "id": "OUT-01",
                "origin": {
                  "country": "US",
                  "name": "Dallas Love Field Airport",
                  "iataCode": "DAL"
                },
                "destination": {
                  "country": "US",
                  "name": "Orlando International Airport",
                  "iataCode": "MCO"
                },
                "departureTime": "2023-07-08T06:35:00+01:00",
                "arrivalTime": "2023-07-08T10:05:00+01:00",
                "bookingClassCode": "W",
                "serviceLevel": "Economy",
                "carrier": {
                  "code": "WN",
                  "name": "Southwest Airlines"
                },
                "flightNumber": "WN770",
                "stopOverAllowed": false
              }
            ]
          },
          {
            "journeySegment": "INBOUND",
            "legs": [
              {
                "id": "IN-01",
                "origin": {
                  "country": "US",
                  "name": "Orlando International Airport",
                  "iataCode": "MCO"
                },
                "destination": {
                  "country": "US",
                  "name": "Dallas Love Field Airport",
                  "iataCode": "DAL"
                },
                "departureTime": "2023-07-10T06:25:00+01:00",
                "arrivalTime": "2023-07-10T08:00:00+01:00",
                "bookingClassCode": "W",
                "serviceLevel": "Economy",
                "carrier": {
                  "code": "WN",
                  "name": "Southwest Airlines"
                },
                "flightNumber": "WN2915",
                "stopOverAllowed": false
              }
            ]
          }
        ]
      }
    ],
    "lodgingData": [
      {
        "bookingReference": "XAXP3JW",
        "groupName": "Marriot Hotels",
        "groupCode": "Marriott",
        "brandName": "Renaissance",
        "brandCode": "BR",
        "checkInDate": "2024-11-15",
        "checkOutDate": "2024-11-16",
        "numberOfGuests": 1,
        "guests": [
          {
            "givenName": "Darryl",
            "familyName": "Prosper"
          }
        ],
        "property": {
          "name": "Renaissance Orlando at SeaWorld",
          "code": "FNA33T6B",
          "address": {
            "streetAddress1": "6677 Sea Harbor Dr",
            "officeBoxNumber": "",
            "locality": "Orlando",
            "region": "FL",
            "postalCode": "32821",
            "country": "US"
          },
          "email": "JasimeHowell34241@gmail.com",
          "phone": {
            "phoneNumber": "1234567890",
            "phoneCountryCode": "+1"
          }
        },
        "customerServicePhone": {
          "phoneNumber": "1234567890",
          "phoneCountryCode": "+1"
        },
        "fireSafetyIndicator": true,
        "rooms": [
          {
            "id": "00001",
            "roomType": "STD",
            "bedType": "KING (type 3 ?)",
            "description": "Standard King Room"
          }
        ]
      }
    ],
    "autoRentalData": [
      {
        "bookingReference": "28088325US6",
        "vehicle": {
          "description": "Group Z - Chevrolet Tahoe or similar",
          "vehicleType": "SUV (type 3)",
          "manufacturer": "Ford",
          "model": "Explorer",
          "numDoors": 5,
          "passengerCapacity": 5,
          "airconditioned": true
        },
        "isSimilarModelAllowed": true,
        "unlimitedMiles": true,
        "drivers": [
          {
            "givenName": "Darryl",
            "familyName": "Prosper"
          }
        ],
        "companyName": "Avis",
        "pickupTime": "2023-07-08T13:00:00Z",
        "returnTime": "2023-07-10T13:00:00Z",
        "pickupLocation": {
          "location": "Avis MCO",
          "isAirport": true,
          "airportIataCode": "MCO",
          "streetAddress1": "1 Jeff Fuqua Blvd",
          "locality": "Orlando",
          "region": "FL",
          "postalCode": "32827",
          "country": "US"
        },
        "returnLocation": {
          "location": "Avis MCO",
          "isAirport": true,
          "airportIataCode": "MCO",
          "streetAddress1": "1 Jeff Fuqua Blvd",
          "locality": "Orlando",
          "region": "FL",
          "postalCode": "32827",
          "country": "US"
        }
      }
    ]
  },
  "rewards": [
    {
      "amountEarned": 1325,
      "rewardProgram": "RAPID REWARDS",
      "rewardName": "RAPID REWARDS",
      "description": "Earn 1325 Rapid Reward points!"
    }
  ],
  "salesChannel": "IBE",
  "hppData": {
    "pageType": "FULL_PAGE_REDIRECT",
    "completionRedirect": {
      "successUrl": "https://merchant-site.com/payments/success",
      "cancelUrl": "https://merchant-site.com/payments/cancel",
      "failureUrl": "https://merchant-site.com/payments/failure"
    },
    "callbackUrl": "https://api.merchant-site.com/payments/cpd/callback",
    "taxesAndFeesBreakdownPage": {
      "sections": [
        {
          "type": "AIR",
          "rows": [
            {
              "title": "US Transportation Tax",
              "amount": {
                "currency": "USD",
                "value": 1000
              },
              "amountDescriptor": "x3 Passengers"
            },
            {
              "title": "US Security Service Fee",
              "amount": {
                "currency": "USD",
                "value": 1000
              },
              "amountDescriptor": "x1 Lap Child"
            }
          ],
          "totalRow": {
            "title": "Total Taxes and Fees",
            "amount": {
              "currency": "USD",
              "value": 4000
            }
          }
        }
      ]
    },
    "breadcrumbs": [
      {
        "title": "Hotel",
        "status": "DONE"
      },
      {
        "title": "Flights",
        "status": "DONE"
      },
      {
        "title": "Rental Car",
        "status": "DONE"
      },
      {
        "title": "Review",
        "status": "DONE"
      },
      {
        "title": "Travelers",
        "status": "DONE"
      },
      {
        "title": "Add Ons",
        "status": "DONE"
      },
      {
        "title": "Payment",
        "status": "IN_PROGRESS"
      },
      {
        "title": "Summary",
        "status": "PENDING"
      }
    ]
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Get-Order-Summary-by-Id

Retrieve the status and summary of a specific order.

Same information can be retrieved from the callback of [Create Order](#tag/Orders/operation/create-order).
This can be polled as an alternative to that callback.

The information from the endpoint will change when the `order.status` has changed. Changes to transactions within an order will not cause a
new version of this resource to be available.

As such, do not use the endpoint to get real-time information about an active order that a buyer is attempting to pay for.
The status will only change once the order is fully paid and has transitioned to the `PAID` state.

For polling, we recommend using the `If-None-Match` header and sending the ETag, so a `304` will be responded with if the resource has not changed.

```java
CompletableFuture<ApiResponse<OrderPaymentSummary>> getOrderSummaryByIdAsync(
    final String orderId,
    final LocalDate ifNoneMatch)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md) **OR** [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to retrieve status of.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `ifNoneMatch` | `LocalDate` | Header, Optional | The `If-None-Match` HTTP request header makes the request conditional.<br>For `GET` and `HEAD` methods, the server will return the requested resource,<br>with a `200` status, only if it doesn't have an `ETag` matching the given ones.<br>For other methods, the request will be processed only if the eventually existing resource's `ETag` doesn't match any of the values listed.<br><br>When the condition fails for `GET` and `HEAD` methods,<br>then the server must return HTTP status code `304` (Not Modified).<br>For methods that apply server-side changes, the status code `412` (Precondition Failed) is used.<br>Note that the server generating a `304` response MUST generate any of the following header fields<br>that would have been sent in a `200` (OK) response to the same request: Cache-Control, Content-Location, Date, ETag, Expires, and Vary.<br><br>The comparison with the stored `ETag` uses the weak comparison algorithm,<br>meaning two files are considered identical if the content is equivalent<br>— they don't have to be identical byte by byte. For example,<br>two pages that differ by their creation date in the footer would still be considered identical.<br><br>When used in combination with `If-Modified-Since`, `If-None-Match` has precedence (if the server supports it).<br><br>There are two common use cases:<br><br>- For `GET` and `HEAD` methods, to update a cached entity that has an associated ETag.<br>- For other methods, and in particular for `PUT`,<br>  `If-None-Match` used with the * value can be used to save a file not known to exist,<br>  guaranteeing that another upload didn't happen before, losing the data of the previous put;<br>  this problem is a variation of the lost update problem. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`OrderPaymentSummary`](../../doc/models/order-payment-summary.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";

ordersApi.getOrderSummaryByIdAsync(orderId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "order": {
    "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
    "status": {
      "type": "ACTIVE"
    },
    "merchantOrderReference": "PNR01",
    "createdAt": "2019-08-24T14:15:22Z",
    "totalPrice": {
      "value": 138900,
      "currency": "USD"
    },
    "links": {
      "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
    }
  },
  "transactions": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 404 | Resource Not Found | `ApiException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Orders-Transactions

Retrieve all transactions connected to an order.

A transaction includes:

- Payments
- Refunds
- Payouts

```java
CompletableFuture<ApiResponse<OrderTransactions>> ordersTransactionsAsync(
    final String orderId)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to retrieve all transactions for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`orders:read`

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`OrderTransactions`](../../doc/models/order-transactions.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";

ordersApi.ordersTransactionsAsync(orderId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Fulfill-Order

Fulfills a completed order.

```java
CompletableFuture<ApiResponse<OrderPaymentSummary>> fulfillOrderAsync(
    final String orderId,
    final UUID idempotencyKey,
    final FulfilledOrder body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to fulfill.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`FulfilledOrder`](../../doc/models/fulfilled-order.md) | Body, Optional | Order fulfillment request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`OrderPaymentSummary`](../../doc/models/order-payment-summary.md).

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
FulfilledOrder body = new FulfilledOrder.Builder(
    FulfillmentStatus.FULFILLED
)
.fulfilledOrderAmount(new NonNegativeAmount.Builder(
        "USD",
        169375L
    )
    .build())
.unfulfilledOrderAmount(new NonNegativeAmount.Builder(
        "USD",
        0L
    )
    .build())
.taxLines(Arrays.asList(
        new FulfilledTaxLine.Builder(
            "Air Taxes and Fees",
            new NonNegativeAmount.Builder(
                "USD",
                10000L
            )
            .build(),
            FulfillmentStatus.FULFILLED
        )
        .build(),
        new FulfilledTaxLine.Builder(
            "Other taxes",
            new NonNegativeAmount.Builder(
                "USD",
                5000L
            )
            .build(),
            FulfillmentStatus.FULFILLED
        )
        .build()
    ))
.lineItems(Arrays.asList(
        FulfilledLineItem.fromFulfilledBundle(
            new FulfilledBundle.Builder(
                Type12.BUNDLE,
                FulfillmentStatus.FULFILLED,
                "Vacation Package",
                "XAXP3JW",
                1,
                new NonNegativeAmount.Builder(
                    "USD",
                    138900L
                )
                .build(),
                new NonNegativeAmount.Builder(
                    "USD",
                    138900L
                )
                .build()
            )
            .build()
        ),
        FulfilledLineItem.fromFulfilledActivity(
            new FulfilledActivity.Builder(
                Type.ACTIVITY,
                FulfillmentStatus.FULFILLED,
                "WonderWorks Orlando",
                "XE-U5B9QQMQGDQEHP",
                1,
                new NonNegativeAmount.Builder(
                    "USD",
                    6400L
                )
                .build(),
                new NonNegativeAmount.Builder(
                    "USD",
                    6400L
                )
                .build()
            )
            .build()
        ),
        FulfilledLineItem.fromFulfilledActivity(
            new FulfilledActivity.Builder(
                Type.ACTIVITY,
                FulfillmentStatus.FULFILLED,
                "Sneakers Painting Class in Celebration Town",
                "XE-UHTFQQCDGDQEHF",
                1,
                new NonNegativeAmount.Builder(
                    "USD",
                    5400L
                )
                .build(),
                new NonNegativeAmount.Builder(
                    "USD",
                    5400L
                )
                .build()
            )
            .build()
        ),
        FulfilledLineItem.fromFulfilledActivity(
            new FulfilledActivity.Builder(
                Type.ACTIVITY,
                FulfillmentStatus.FULFILLED,
                "Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch",
                "XE-TDBUQQHMG4QQAH",
                1,
                new NonNegativeAmount.Builder(
                    "USD",
                    3675L
                )
                .build(),
                new NonNegativeAmount.Builder(
                    "USD",
                    3675L
                )
                .build()
            )
            .build()
        )
    ))
.build();

ordersApi.fulfillOrderAsync(orderId, null, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Confirm-Payments

Before the payment can transition to a PAID state, the terms and conditions must be accepted.
Each payment can mark itself as accepting those terms, but if the payments weren't marked so,
an additional call to this endpoint would be required after all the payments have been made.

```java
CompletableFuture<ApiResponse<Void>> confirmPaymentsAsync(
    final String orderId,
    final UUID idempotencyKey)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | Order to accept Terms and Conditions for<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**204**: Accepted

`void`

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");

ordersApi.confirmPaymentsAsync(orderId, idempotencyKey).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Create-Fingerprint

Creates a new fingerprint for a buyer.

```java
CompletableFuture<ApiResponse<Void>> createFingerprintAsync(
    final String orderId,
    final UUID idempotencyKey,
    final BuyerFingerprint body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `String` | Template, Required | OrderId to save the fingerprint against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`BuyerFingerprint`](../../doc/models/buyer-fingerprint.md) | Body, Optional | Buyer Fingerprint to be saved. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

**204**: No Content

`void`

## Example Usage

```java
String orderId = "ord_s5raFzPCU3yqlVJiTcI7FN";
UUID idempotencyKey = UUID.fromString("37ca9c97-d1d1-4c62-89e8-706891a563ed");
BuyerFingerprint body = new BuyerFingerprint.Builder()
    .deviceOs(DeviceOs.IOS)
    .fingerprints(Arrays.asList(
        new Fingerprint.Builder(
            "Accertify",
            "1234567890"
        )
        .build()
    ))
    .build();

ordersApi.createFingerprintAsync(orderId, idempotencyKey, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Create-Connected-Order

Creates an order connected to other orders within an existing Order Group.

An Order Group is made by passing an `orderGroupId` when [creating an order](#tag/Orders/operation/create-order).

```java
CompletableFuture<ApiResponse<OrderCore>> createConnectedOrderAsync(
    final String orderGroupId,
    final UUID idempotencyKey,
    final Order body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderGroupId` | `String` | Template, Required | Order group in which to make the connected order.<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `50` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Order`](../../doc/models/order.md) | Body, Optional | Order request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`OrderCore`](../../doc/models/order-core.md).

## Related Callbacks

| Name | Description |
|  --- | --- |
| [Completion](../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## Example Usage

```java
String orderGroupId = "20241102SPNR123";
Order body = new Order.Builder(
    "XAXP3JW",
    new PriceSummary.Builder(
        Arrays.asList(
            LineItem.fromBundle(
                new Bundle.Builder(
                    Type12.BUNDLE,
                    "Vacation Package",
                    "XAXP3JW",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        141896L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        138900L
                    )
                    .build(),
                    Arrays.asList(
                        BundledItem.fromBundledAirlineFare(
                            new BundledAirlineFare.Builder(
                                Type1.AIRLINE_FARE,
                                "Adult Airline Fare",
                                "airline adt fare",
                                1,
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    60196L
                                )
                                .build(),
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    60196L
                                )
                                .build(),
                                "PNR1111",
                                "SouthWest Airlines",
                                Arrays.asList(
                                    "WLN0P2H"
                                ),
                                ItineraryType.ROUND_TRIP
                            )
                            .passengerIds(Arrays.asList(
                                    "1"
                                ))
                            .passengerTypeCode("ADT")
                            .build()
                        ),
                        BundledItem.fromBundledLodgingReservation(
                            new BundledLodgingReservation.Builder(
                                Type10.LODGING_RESERVATION,
                                "Hotel Fare",
                                "hotel fare",
                                1,
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    36000L
                                )
                                .build(),
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    36000L
                                )
                                .build(),
                                "XAXP3JW"
                            )
                            .build()
                        ),
                        BundledItem.fromBundledAutoRental(
                            new BundledAutoRental.Builder(
                                Type3.AUTO_RENTAL,
                                "Auto Rental Fare",
                                "auto rental fare",
                                1,
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    45700L
                                )
                                .build(),
                                new NonNegativeAmount.Builder(
                                    "USD",
                                    45700L
                                )
                                .build(),
                                "28088325US6"
                            )
                            .build()
                        )
                    )
                )
                .build()
            ),
            LineItem.fromActivity(
                new Activity.Builder(
                    Type.ACTIVITY,
                    "WonderWorks Orlando",
                    "XE-U5B9QQMQGDQEHP",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        6400L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        6400L
                    )
                    .build(),
                    DateTimeHelper.fromRfc8601DateTime("2023-07-08T12:13:14+01:00")
                )
                .location(new Location.Builder(
                        "US",
                        "Orlando"
                    )
                    .build())
                .supplierName("WonderWorks")
                .build()
            ),
            LineItem.fromActivity(
                new Activity.Builder(
                    Type.ACTIVITY,
                    "Sneakers Painting Class in Celebration Town",
                    "XE-UHTFQQCDGDQEHF",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        5400L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        5400L
                    )
                    .build(),
                    DateTimeHelper.fromRfc8601DateTime("2023-07-08T12:13:14+01:00")
                )
                .location(new Location.Builder(
                        "US",
                        "Orlando"
                    )
                    .build())
                .supplierName("Sneakers Painting")
                .build()
            ),
            LineItem.fromActivity(
                new Activity.Builder(
                    Type.ACTIVITY,
                    "Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch",
                    "XE-TDBUQQHMG4QQAH",
                    1,
                    new NonNegativeAmount.Builder(
                        "USD",
                        3675L
                    )
                    .build(),
                    new NonNegativeAmount.Builder(
                        "USD",
                        3675L
                    )
                    .build(),
                    DateTimeHelper.fromRfc8601DateTime("2023-07-08T12:13:14+01:00")
                )
                .location(new Location.Builder(
                        "US",
                        "Orlando"
                    )
                    .build())
                .supplierName("Airboat Inc")
                .build()
            )
        ),
        new NonNegativeAmount.Builder(
            "USD",
            169375L
        )
        .build()
    )
    .taxLines(Arrays.asList(
            new Tax.Builder(
                "Air Taxes and Fees",
                new NonNegativeAmount.Builder(
                    "USD",
                    10000L
                )
                .build()
            )
            .build()
        ))
    .build(),
    SalesChannel.IBE,
    new HppData.Builder(
        new CompletionRedirect.Builder(
            "https://merchant-site.com/payments/success",
            "https://merchant-site.com/payments/cancel",
            "https://merchant-site.com/payments/failure"
        )
        .build(),
        new TaxesAndFeesBreakdownPage.Builder(
            Arrays.asList(
                new InformationalPriceSection.Builder(
                    Arrays.asList(
                        new InformationalPriceRow.Builder(
                            "US Transportation Tax",
                            new Amount.Builder(
                                "USD",
                                1000L
                            )
                            .build()
                        )
                        .amountDescriptor("x3 Passengers")
                        .build(),
                        new InformationalPriceRow.Builder(
                            "US Security Service Fee",
                            new Amount.Builder(
                                "USD",
                                1000L
                            )
                            .build()
                        )
                        .amountDescriptor("x1 Lap Child")
                        .build()
                    ),
                    new TotalRow.Builder(
                        "Total Taxes and Fees",
                        new Amount.Builder(
                            "USD",
                            4000L
                        )
                        .build()
                    )
                    .build()
                )
                .type("AIR")
                .build()
            )
        )
        .build(),
        Arrays.asList(
            new Breadcrumb.Builder(
                "Hotel",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Flights",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Rental Car",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Review",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Travelers",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Add Ons",
                Status.DONE
            )
            .build(),
            new Breadcrumb.Builder(
                "Payment",
                Status.IN_PROGRESS
            )
            .build(),
            new Breadcrumb.Builder(
                "Summary",
                Status.PENDING
            )
            .build()
        )
    )
    .pageType(PageType.FULL_PAGE_REDIRECT)
    .callbackUrl("https://api.merchant-site.com/payments/cpd/callback")
    .build()
)
.buyer(new Buyer.Builder(
        false,
        "A012345678"
    )
    .name(new CompletePersonName.Builder(
            "John",
            "Smith"
        )
        .build())
    .country("US")
    .build())
.industryData(new IndustryData.Builder()
        .airlineData(Arrays.asList(
            new AirlineIndustryData.Builder(
                "PNR1111",
                ItineraryType.ROUND_TRIP,
                Arrays.asList(
                    new Passenger.Builder(
                        "DARRYL",
                        "PROSPER",
                        "1",
                        "ADT"
                    )
                    .namePrefix("Mr.")
                    .dateOfBirth(DateTimeHelper.fromSimpleDate("2000-01-01"))
                    .gender(Gender.MALE)
                    .email("JasimeHowell34241@gmail.com")
                    .phone(new Phone.Builder(
                            "1234567890",
                            "+1"
                        )
                        .build())
                    .build()
                ),
                Arrays.asList(
                    new TravelJourney.Builder(
                        JourneySegment.OUTBOUND,
                        Arrays.asList(
                            new TravelLeg.Builder(
                                "OUT-01",
                                new Airport.Builder(
                                    "US",
                                    "Dallas Love Field Airport",
                                    "DAL"
                                )
                                .build(),
                                new Airport.Builder(
                                    "US",
                                    "Orlando International Airport",
                                    "MCO"
                                )
                                .build(),
                                DateTimeHelper.fromRfc8601DateTime("2023-07-08T06:35:00+01:00"),
                                DateTimeHelper.fromRfc8601DateTime("2023-07-08T10:05:00+01:00")
                            )
                            .bookingClassCode("W")
                            .serviceLevel("Economy")
                            .carrier(new Carrier.Builder(
                                    "WN",
                                    "Southwest Airlines"
                                )
                                .build())
                            .flightNumber("WN770")
                            .stopOverAllowed(false)
                            .build()
                        )
                    )
                    .build()
                )
            )
            .build()
        ))
        .build())
.build();

ordersApi.createConnectedOrderAsync(orderGroupId, null, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Example Response *(as JSON)*

```json
{
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "status": {
    "type": "ACTIVE"
  },
  "merchantOrderReference": "PNR01",
  "createdAt": "2019-08-24T14:15:22Z",
  "totalPrice": {
    "value": 138900,
    "currency": "USD"
  },
  "links": {
    "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |


# Refund-Order-Group

Refunds an entire order group.

An Order Group is made by passing an `orderGroupId` when [creating an order](#tag/Orders/operation/create-order).

```java
CompletableFuture<ApiResponse<RefundOrderGroupPost201Response>> refundOrderGroupAsync(
    final String orderGroupId,
    final UUID idempotencyKey,
    final RefundRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderGroupId` | `String` | Template, Required | Order to fulfill.<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `50` |
| `idempotencyKey` | `UUID` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`RefundRequest`](../../doc/models/refund-request.md) | Body, Optional | Refund request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`RefundOrderGroupPost201Response`](../../doc/models/refund-order-group-post-201-response.md).

## Example Usage

```java
String orderGroupId = "20241102SPNR123";
RefundRequest body = new RefundRequest.Builder(
    RefundType.PARTIAL,
    new NonNegativeAmount.Builder(
        "USD",
        10000L
    )
    .build()
)
.reason(new RefundReason.Builder(
        "XY",
        "Service unfulfilled."
    )
    .build())
.channel("IBE")
.custom(new LinkedHashMap<String, Object>() {{
        put("customProperty1", ApiHelper.deserialize("{\"detail\":\"Custom Value\"}"));
        put("customProperty2", ApiHelper.deserialize("{\"detail\":\"Other Value\"}"));
    }})
.build();

ordersApi.refundOrderGroupAsync(orderGroupId, null, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof ProblemException) {
        ProblemException problemException = (ProblemException) cause;
        problemException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `ApiException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `ApiException` |
| 503 | Service Unavailable | `ApiException` |

