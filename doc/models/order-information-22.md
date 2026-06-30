
# Order Information 22

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bill_to` | [`BillTo9`](../../doc/models/bill-to-9.md) | Optional | - |
| `ship_to` | [`ShipTo7`](../../doc/models/ship-to-7.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information22 = OrderInformation22.new(
  bill_to: BillTo9.new(
    first_name: 'firstName4',
    last_name: 'lastName2',
    address1: 'address16',
    address2: 'address20',
    locality: 'locality8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo7.new(
    first_name: 'firstName0',
    last_name: 'lastName8',
    address1: 'address12',
    address2: 'address26',
    locality: 'locality4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

