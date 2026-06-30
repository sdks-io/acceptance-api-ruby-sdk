
# Order Information 34

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails36`](../../doc/models/amount-details-36.md) | Optional | - |
| `bill_to` | [`BillTo57`](../../doc/models/bill-to-57.md) | Optional | - |
| `ship_to` | [`ShipTo26`](../../doc/models/ship-to-26.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information34 = OrderInformation34.new(
  amount_details: AmountDetails36.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bill_to: BillTo57.new(
    address1: 'address16',
    address2: 'address20',
    address3: 'address38',
    address4: 'address42',
    administrative_area: 'administrativeArea4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo26.new(
    address1: 'address12',
    address2: 'address26',
    address3: 'address34',
    address4: 'address48',
    administrative_area: 'administrativeArea0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

