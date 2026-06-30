
# Tms Authorization Options

*This model accepts additional fields of type Object.*

## Structure

`TmsAuthorizationOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `initiator` | [`Initiator2`](../../doc/models/initiator-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tms_authorization_options = TmsAuthorizationOptions.new(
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
)
```

