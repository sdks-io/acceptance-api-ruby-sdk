
# Processing Information 28

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation28`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorization_options` | [`TmsAuthorizationOptions`](../../doc/models/tms-authorization-options.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information28 = ProcessingInformation28.new(
  authorization_options: TmsAuthorizationOptions.new(
    initiator: Initiator2.new(
      merchant_initiated_transaction: MerchantInitiatedTransaction1.new(
        previous_transaction_id: 'previousTransactionId8',
        original_authorized_amount: 'originalAuthorizedAmount2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

