
# Merchant Initiated Transaction 1

*This model accepts additional fields of type Object.*

## Structure

`MerchantInitiatedTransaction1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `previous_transaction_id` | `String` | Optional | Network transaction identifier that was returned in the payment response field _processorInformation.transactionID_<br>in the reply message for either the original merchant-initiated payment in the series or the previous<br>merchant-initiated payment in the series.<br><br>**Constraints**: *Maximum Length*: `15` |
| `original_authorized_amount` | `String` | Optional | Amount of the original authorization.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_initiated_transaction1 = MerchantInitiatedTransaction1.new(
  previous_transaction_id: 'previousTransactionId0',
  original_authorized_amount: 'originalAuthorizedAmount4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

