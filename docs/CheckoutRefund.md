
# CheckoutRefund


## Properties

Name | Type
------------ | -------------
`uuid` | string
`merchantRefundRef` | string
`reason` | string
`status` | string
`amount` | number
`currency` | string
`initiatedBy` | [CheckoutRefundInitiatedBy](CheckoutRefundInitiatedBy.md)
`createdAt` | Date
`completedAt` | Date
`payments` | [Array&lt;CheckoutRefundPayment&gt;](CheckoutRefundPayment.md)

## Example

```typescript
import type { CheckoutRefund } from '@maytes/api-client-ts'

// TODO: Update the object below with actual values
const example = {
  "uuid": null,
  "merchantRefundRef": null,
  "reason": null,
  "status": null,
  "amount": null,
  "currency": null,
  "initiatedBy": null,
  "createdAt": null,
  "completedAt": null,
  "payments": null,
} satisfies CheckoutRefund

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutRefund
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


