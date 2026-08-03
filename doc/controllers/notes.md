# Notes

Manage notes

```java
NotesApi notesApi = client.getNotesApi();
```

## Class Name

`NotesApi`

## Methods

* [Create-Note](../../doc/controllers/notes.md#create-note)
* [Get-Note-by-Id](../../doc/controllers/notes.md#get-note-by-id)


# Create-Note

Create a new note for a payment.

```java
CompletableFuture<ApiResponse<Note>> createNoteAsync(
    final NoteRequest body)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`NoteRequest`](../../doc/models/note-request.md) | Body, Optional | Request body containing the note details. |

## Requires scope

### cpdIssuedJWT

`notes:write`

## Response Type

**201**: Created

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Note`](../../doc/models/note.md).

## Example Usage

```java
NoteRequest body = new NoteRequest.Builder(
    "ord_1234567890",
    "TRANSACTION_EVENT",
    "This is a note about the transaction."
)
.build();

notesApi.createNoteAsync(body).thenAccept(result -> {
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


# Get-Note-by-Id

Retrieve a specific note by its ID.

```java
CompletableFuture<ApiResponse<Note>> getNoteByIdAsync(
    final String noteId)
```

## Authentication

This endpoint requires [cpdIssuedJWT](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `noteId` | `String` | Template, Required | Unique identifier of the note.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^not_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`notes:read`

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`Note`](../../doc/models/note.md).

## Example Usage

```java
String noteId = "not_s5raFzPCU3yqlVJiTcI7FN";

notesApi.getNoteByIdAsync(noteId).thenAccept(result -> {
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
| 404 | Resource Not Found | `ApiException` |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |

