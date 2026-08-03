
# Password Change Type

If the buyer has changed their password before and if it was recent or historical.

## Enumeration

`PasswordChangeType`

## Fields

| Name |
|  --- |
| `CHANGED_NOW` |
| `CHANGED_PAST` |
| `NEVER_CHANGED` |

## Example

```java
import app.cellpoint.us.api.payments.models.PasswordChangeType;

PasswordChangeType passwordChangeType = PasswordChangeType.CHANGED_NOW;
```

