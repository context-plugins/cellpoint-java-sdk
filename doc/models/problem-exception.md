
# Problem Exception

The Problem Details JSON Object [[RFC7807](https://tools.ietf.org/html/rfc7807)].

*This model accepts additional fields of type Object.*

## Structure

`ProblemException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | `String` | Optional | A URI reference [[RFC3986](https://tools.ietf.org/html/rfc3986)] that identifies the problem type. It should provide human-readable documentation for the problem type. When this member is not present, its value is assumed to be "about:blank". | String getType() | setType(String type) |
| `Title` | `String` | Optional | A short, human-readable summary of the problem type. It SHOULD NOT change from occurrence to occurrence of the problem, except for purposes of localization. | String getTitle() | setTitle(String title) |
| `Status` | `Integer` | Optional | The HTTP status code.<br><br>**Constraints**: `>= 400`, `<= 599` | Integer getStatus() | setStatus(Integer status) |
| `Detail` | `String` | Optional | A human-readable explanation specific to this occurrence of the problem. | String getDetail() | setDetail(String detail) |
| `Instance` | `String` | Optional | A URI reference that identifies the specific occurrence of the problem.  It may or may not yield further information if dereferenced. | String getInstance() | setInstance(String instance) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
try {
    // make the API call
} catch (ProblemException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

