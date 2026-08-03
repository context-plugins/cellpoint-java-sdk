
# Type 18

Type of fraud assessment being performed.

Options:

  <table>
    <thead>
      <tr>
        <th>Type</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>PRE_AUTHORIZATION</td>
        <td>Assessment is performed before authorization.</td>
      </tr>
      <tr>
        <td>POST_AUTHORIZATION</td>
        <td>Assessment is performed after authorization.</td>
      </tr>
    </tbody>
  </table>


## Enumeration

`Type18`

## Fields

| Name |
|  --- |
| `PRE_AUTHORIZATION` |
| `POST_AUTHORIZATION` |

## Example

```java
import app.cellpoint.us.api.payments.models.Type18;

Type18 type18 = Type18.PRE_AUTHORIZATION;
```

