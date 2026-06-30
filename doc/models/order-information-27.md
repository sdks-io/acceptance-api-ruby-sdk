
# Order Information 27

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails29`](../../doc/models/amount-details-29.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information27 = OrderInformation27.new(
  amount_details: AmountDetails29.new(
    total_amount: 'totalAmount4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

