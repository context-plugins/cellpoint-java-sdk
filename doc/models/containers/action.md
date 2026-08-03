
# Action

The action to be taken on the transaction.

## Class Name

`Action`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`PayPalAction`](../../../doc/models/pay-pal-action.md) | Action.fromPayPalAction(PayPalAction payPalAction) |
| [`RedirectAction`](../../../doc/models/redirect-action.md) | Action.fromRedirectAction(RedirectAction redirectAction) |

## PayPalAction

### Initialization Code

#### Example

```java
Action.fromPayPalAction(
        new PayPalAction.Builder(
            ActionType.REDIRECT,
            "5O8739334X",
            "https://example.com/paypal-redirect",
            "POST"
        )
        .build()
    )
```

## RedirectAction

### Initialization Code

#### Example

```java
Action.fromRedirectAction(
        new RedirectAction.Builder(
            ActionType.REDIRECT,
            "https://example.com/redirect",
            "POST"
        )
        .build()
    )
```

