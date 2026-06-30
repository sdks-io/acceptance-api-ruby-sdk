
# Order Information 20

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails5`](../../doc/models/amount-details-5.md) | Optional | - |
| `bill_to` | [`BillTo7`](../../doc/models/bill-to-7.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information20 = OrderInformation20.new(
  amount_details: AmountDetails5.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bill_to: BillTo7.new(
    address1: 'address16',
    address2: 'address20',
    administrative_area: 'administrativeArea4',
    building_number: 'buildingNumber8',
    company: 'company8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

