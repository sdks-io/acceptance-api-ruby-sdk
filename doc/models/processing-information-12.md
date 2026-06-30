
# Processing Information 12

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bank_transfer_options` | [`BankTransferOptions3`](../../doc/models/bank-transfer-options-3.md) | Optional | - |
| `enhanced_data_enabled` | `TrueClass \| FalseClass` | Optional | The possible values for the reply field are:<br><br>- `true` : the airline data was included in the request to the processor.<br>- `false` : the airline data was not included in the request to the processor.<br><br>Returned by authorization, capture, or credit services. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information12 = ProcessingInformation12.new(
  bank_transfer_options: BankTransferOptions3.new(
    settlement_method: 'settlementMethod4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  enhanced_data_enabled: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

