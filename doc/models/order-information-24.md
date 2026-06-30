
# Order Information 24

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails26`](../../doc/models/amount-details-26.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information24 = OrderInformation24.new(
  amount_details: AmountDetails26.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    sub_total_amount: 'subTotalAmount0',
    handling_amount: 'handlingAmount2',
    shipping_amount: 'shippingAmount6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

