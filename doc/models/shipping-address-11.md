
# Shipping Address 11

*This model accepts additional fields of type Object.*

## Structure

`ShippingAddress11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Customers Shipping Addresses. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
shipping_address11 = ShippingAddress11.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/shipping-addresses',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

