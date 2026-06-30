
# Order Information 4

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails6`](../../doc/models/amount-details-6.md) | Optional | - |
| `line_items` | [`Array[LineItem1]`](../../doc/models/line-item-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information4 = OrderInformation4.new(
  amount_details: AmountDetails6.new(
    service_fee_amount: 'serviceFeeAmount2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  line_items: [
    LineItem1.new(
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    LineItem1.new(
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    LineItem1.new(
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

