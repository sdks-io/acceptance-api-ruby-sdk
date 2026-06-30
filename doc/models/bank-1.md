
# Bank 1

*This model accepts additional fields of type Object.*

## Structure

`Bank1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`Account2`](../../doc/models/account-2.md) | Optional | - |
| `corrected_routing_number` | `String` | Optional | Corrected account number from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `9` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank1 = Bank1.new(
  account: Account2.new(
    corrected_account_number: 'correctedAccountNumber4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  corrected_routing_number: 'correctedRoutingNumber6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

