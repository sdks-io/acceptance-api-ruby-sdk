
# Order Information 19

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bill_to` | [`BillTo6`](../../doc/models/bill-to-6.md) | Optional | - |
| `ship_to` | [`ShipTo6`](../../doc/models/ship-to-6.md) | Optional | - |
| `amount_details` | [`AmountDetails22`](../../doc/models/amount-details-22.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information19 = OrderInformation19.new(
  bill_to: BillTo6.new(
    first_name: 'firstName4',
    last_name: 'lastName2',
    name_suffix: 'nameSuffix8',
    address1: 'address16',
    address2: 'address20',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo6.new(
    first_name: 'firstName0',
    last_name: 'lastName8',
    address1: 'address12',
    address2: 'address26',
    locality: 'locality4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  amount_details: AmountDetails22.new(
    refund_balance: 'refundBalance2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

