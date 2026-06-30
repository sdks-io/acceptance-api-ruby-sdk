
# Order Information 32

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ship_to` | [`ShipTo13`](../../doc/models/ship-to-13.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information32 = OrderInformation32.new(
  ship_to: ShipTo13.new(
    first_name: 'firstName0',
    last_name: 'lastName8',
    address1: 'address12',
    address2: 'address26',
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

