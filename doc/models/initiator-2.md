
# Initiator 2

*This model accepts additional fields of type Object.*

## Structure

`Initiator2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_initiated_transaction` | [`MerchantInitiatedTransaction1`](../../doc/models/merchant-initiated-transaction-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
initiator2 = Initiator2.new(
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
)
```

