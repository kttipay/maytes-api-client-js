
# CheckoutCreated


## Properties

Name | Type
------------ | -------------
`checkoutUuid` | string
`status` | string
`checkoutUrl` | string
`refundUrl` | string
`expiresAt` | Date

## Example

```typescript
import type { CheckoutCreated } from '@maytes/api-client-ts'

// TODO: Update the object below with actual values
const example = {
  "checkoutUuid": null,
  "status": null,
  "checkoutUrl": null,
  "refundUrl": null,
  "expiresAt": null,
} satisfies CheckoutCreated

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutCreated
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


