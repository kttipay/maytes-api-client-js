
# CheckoutRefundPayment


## Properties

Name | Type
------------ | -------------
`paymentUuid` | string
`amount` | number
`method` | string
`status` | string
`failureReason` | string
`providerRefundId` | string

## Example

```typescript
import type { CheckoutRefundPayment } from '@maytes/api-client-ts'

// TODO: Update the object below with actual values
const example = {
  "paymentUuid": null,
  "amount": null,
  "method": null,
  "status": null,
  "failureReason": null,
  "providerRefundId": null,
} satisfies CheckoutRefundPayment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutRefundPayment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


