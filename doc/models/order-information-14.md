
# Order Information 14

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails5`](../../doc/models/amount-details-5.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information14 = OrderInformation14.new(
  amount_details: AmountDetails5.new(
    total_amount: 'totalAmount4',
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

