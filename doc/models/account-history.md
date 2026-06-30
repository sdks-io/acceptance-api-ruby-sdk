
# Account History

*This model accepts additional fields of type Object.*

## Structure

`AccountHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_use_of_shipping_address` | `TrueClass \| FalseClass` | Optional | Applicable when this is not a guest account. |
| `shipping_address_usage_date` | `String` | Optional | Date when the shipping address for this transaction was first used.<br>Recommended for Discover ProtectBuy.<br>If `firstUseOfShippingAddress` is false and not a guest account, then this date is entered.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_history = AccountHistory.new(
  first_use_of_shipping_address: false,
  shipping_address_usage_date: 'shippingAddressUsageDate4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

