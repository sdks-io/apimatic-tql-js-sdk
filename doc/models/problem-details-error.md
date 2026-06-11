
# Problem Details Error

[RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) Problem Details response returned for validation errors and other non-success outcomes.

*This model accepts additional fields of type unknown.*

## Structure

`ProblemDetailsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `string \| undefined` | Optional | Short, human-readable summary of the problem type. |
| `status` | `number \| undefined` | Optional | HTTP status code. |
| `detail` | `string \| undefined` | Optional | Detailed, human-readable explanation specific to this occurrence. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "title": "Validation Error",
  "status": 400,
  "detail": "The 'loadNumber' field is required and was not provided.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

