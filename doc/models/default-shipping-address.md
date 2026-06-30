
# Default Shipping Address

*This model accepts additional fields of type Object.*

## Structure

`DefaultShippingAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The Id of the Customers default Shipping Address |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
default_shipping_address = DefaultShippingAddress.new(
  id: 'id8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

