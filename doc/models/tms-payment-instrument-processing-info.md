
# Tms Payment Instrument Processing Info

*This model accepts additional fields of type Object.*

## Structure

`TmsPaymentInstrumentProcessingInfo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bill_payment_program_enabled` | `TrueClass \| FalseClass` | Optional | Flag that indicates that this is a payment for a bill or for an existing contractual loan.<br>Possible Values:<br><br>- `true`: Bill payment or loan payment.<br>- `false` (default): Not a bill payment or loan payment.<br><br># For processor-specific details, see the `bill_payment` field description in [Credit Card Services Using the SCMP API.]( |
| `bank_transfer_options` | [`BankTransferOptions4`](../../doc/models/bank-transfer-options-4.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tms_payment_instrument_processing_info = TmsPaymentInstrumentProcessingInfo.new(
  bill_payment_program_enabled: false,
  bank_transfer_options: BankTransferOptions4.new(
    sec_code: 'SECCode6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

