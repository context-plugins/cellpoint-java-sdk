
# Identifying Document

Documents that identify an individual.

*This model accepts additional fields of type Object.*

## Structure

`IdentifyingDocument`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`IdentifyingDocumentType`](../../doc/models/identifying-document-type.md) | Required | Identification document types. | IdentifyingDocumentType getType() | setType(IdentifyingDocumentType type) |
| `Number` | `String` | Required | Identification number.<br><br>**Constraints**: *Maximum Length*: `100` | String getNumber() | setNumber(String number) |
| `Description` | `String` | Optional | Optional description or more information about the document. | String getDescription() | setDescription(String description) |
| `IssuingCountry` | `String` | Optional | Country where identifying document was issued.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` | String getIssuingCountry() | setIssuingCountry(String issuingCountry) |
| `IssuingAuthority` | `String` | Optional | Authority that issued the identifying document. | String getIssuingAuthority() | setIssuingAuthority(String issuingAuthority) |
| `Nationality` | `String` | Optional | Country that person belongs to via origin, birth, or naturalization.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` | String getNationality() | setNationality(String nationality) |
| `PlaceOfBirth` | `String` | Optional | - | String getPlaceOfBirth() | setPlaceOfBirth(String placeOfBirth) |
| `IssueDate` | `LocalDate` | Optional | Issue date of identifying document.<br><br>Format ISO-8601: YYYY-MM-DD | LocalDate getIssueDate() | setIssueDate(LocalDate issueDate) |
| `ExpiryDate` | `LocalDate` | Optional | Expiry date of identification.<br><br>Format ISO-8601: YYYY-MM-DD | LocalDate getExpiryDate() | setExpiryDate(LocalDate expiryDate) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example

```java
import app.cellpoint.us.api.payments.ApiHelper;
import app.cellpoint.us.api.payments.DateTimeHelper;
import app.cellpoint.us.api.payments.models.IdentifyingDocument;
import app.cellpoint.us.api.payments.models.IdentifyingDocumentType;
import java.io.IOException;

IdentifyingDocument identifyingDocument = new IdentifyingDocument.Builder(
    IdentifyingDocumentType.PASSPORT,
    "010101011"
)
.description("Description for the document")
.issuingCountry("US")
.issuingAuthority("United States Department of State")
.nationality("US")
.placeOfBirth("NEW YORK, U.S.A.")
.issueDate(DateTimeHelper.fromSimpleDate("2000-01-01"))
.expiryDate(DateTimeHelper.fromSimpleDate("2099-12-31"))
.additionalProperty("exampleAdditionalProperty", ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

