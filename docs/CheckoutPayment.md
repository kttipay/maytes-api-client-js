
# CheckoutPayment


## Properties

Name | Type
------------ | -------------
`uuid` | string
`type` | string
`status` | string
`amount` | number
`serviceFeeAmount` | number
`capturedAmount` | number
`currency` | string
`capturedAt` | Date
`refundedAmount` | number
`refundableAmount` | number
`receiptNumber` | string
`providerPaymentIntentId` | string
`providerChargeId` | string
`paymentMethod` | [CheckoutPaymentMethod](CheckoutPaymentMethod.md)
`payer` | [CheckoutPaymentPayer](CheckoutPaymentPayer.md)
`refunds` | [Array&lt;CheckoutPaymentRefund&gt;](CheckoutPaymentRefund.md)

## Example

```typescript
import type { CheckoutPayment } from '@maytes/api-client-ts'

// TODO: Update the object below with actual values
const example = {
  "uuid": null,
  "type": null,
  "status": null,
  "amount": null,
  "serviceFeeAmount": null,
  "capturedAmount": null,
  "currency": null,
  "capturedAt": null,
  "refundedAmount": null,
  "refundableAmount": null,
  "receiptNumber": null,
  "providerPaymentIntentId": null,
  "providerChargeId": null,
  "paymentMethod": null,
  "payer": null,
  "refunds": null,
} satisfies CheckoutPayment

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CheckoutPayment
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


