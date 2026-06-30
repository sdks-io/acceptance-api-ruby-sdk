
# Order Information 25

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation25`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bill_to` | [`BillTo11`](../../doc/models/bill-to-11.md) | Optional | - |
| `ship_to` | [`ShipTo8`](../../doc/models/ship-to-8.md) | Optional | - |
| `amount_details` | [`AmountDetails27`](../../doc/models/amount-details-27.md) | Optional | - |
| `shipping_details` | [`ShippingDetails5`](../../doc/models/shipping-details-5.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information25 = OrderInformation25.new(
  bill_to: BillTo11.new(
    title: 'title4',
    first_name: 'firstName4',
    middle_name: 'middleName6',
    last_name: 'lastName2',
    name_suffix: 'nameSuffix8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo8.new(
    method: 'method8',
    first_name: 'firstName0',
    last_name: 'lastName8',
    address1: 'address12',
    address2: 'address26',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  amount_details: AmountDetails27.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  shipping_details: ShippingDetails5.new(
    shipping_method: 'shippingMethod6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

