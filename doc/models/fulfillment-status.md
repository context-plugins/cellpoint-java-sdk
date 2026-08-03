
# Fulfillment Status

Result of the fulfillment.

On `PARTIAL`, the amount that was fulfilled must be specified.

## Enumeration

`FulfillmentStatus`

## Fields

| Name |
|  --- |
| `FULFILLED` |
| `PARTIAL` |
| `UNFULFILLED` |

## Example

```java
import app.cellpoint.us.api.payments.models.FulfillmentStatus;

FulfillmentStatus fulfillmentStatus = FulfillmentStatus.FULFILLED;
```

