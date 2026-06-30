
# Order Information 2

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails3`](../../doc/models/amount-details-3.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information2 = OrderInformation2.new(
  amount_details: AmountDetails3.new(
    additional_amount: 'additionalAmount8',
    currency: 'currency0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

