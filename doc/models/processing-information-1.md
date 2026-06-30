
# Processing Information 1

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bank_transfer_options` | [`BankTransferOptions1`](../../doc/models/bank-transfer-options-1.md) | Optional | - |
| `payment_solution` | `String` | Optional | Type of digital payment solution for the transaction. Possible Values:<br><br>- `visacheckout`: Visa Checkout. This value is required for Visa Checkout transactions. For details, see `payment_solution` field description in [Visa Checkout Using the REST API.](<br>- `001`: Apple Pay.<br>- `004`: Visa Acceptance In-App Solution.<br>- `005`: Masterpass. This value is required for Masterpass transactions on OmniPay Direct.<br>- `006`: Android Pay.<br>- `007`: Chase Pay.<br>- `008`: Samsung Pay.<br>- `012`: Google Pay.<br>- `013`: Visa Acceptance P2PE Decryption<br>- `014`: Mastercard credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `015`: Visa credential on file (COF) payment network token. Returned in authorizations that use a payment network token associated with a TMS token.<br>- `027`: Click to Pay.<br><br>**Constraints**: *Maximum Length*: `12` |
| `enhanced_data_enabled` | `TrueClass \| FalseClass` | Optional | The possible values for the reply field are:<br><br>- `true` : the airline data was included in the request to the processor.<br>- `false` : the airline data was not included in the request to the processor.<br><br>Returned by authorization, capture, or credit services. |
| `capture_options` | [`CaptureOptions1`](../../doc/models/capture-options-1.md) | Optional | - |
| `authorization_options` | [`AuthorizationOptions2`](../../doc/models/authorization-options-2.md) | Optional | - |
| `purchase_options` | [`PurchaseOptions1`](../../doc/models/purchase-options-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information1 = ProcessingInformation1.new(
  bank_transfer_options: BankTransferOptions1.new(
    settlement_method: 'settlementMethod4',
    fraud_screening_level: 'fraudScreeningLevel0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_solution: 'paymentSolution4',
  enhanced_data_enabled: false,
  capture_options: CaptureOptions1.new(
    final_capture: 'finalCapture8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  authorization_options: AuthorizationOptions2.new(
    service_type: 'serviceType8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

