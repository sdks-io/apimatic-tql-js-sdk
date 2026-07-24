
# Problem Details Error

*This model accepts additional fields of type unknown.*

## Structure

`ProblemDetailsError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| null \| undefined` | Optional | - |
| `title` | `string \| null \| undefined` | Optional | - |
| `status` | `number \| null \| undefined` | Optional | - |
| `detail` | `string \| null \| undefined` | Optional | - |
| `instance` | `string \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example

```ts
try {
  // make the API call
} catch (error) {
  if (error instanceof ProblemDetailsError) {
    console.log(error.result);
  }
}
```

