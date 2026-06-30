
# Self 26

*This model accepts additional fields of type Object.*

## Structure

`Self26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Customers Shipping Address |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self26 = Self26.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/shipping-addresses/D9F3439F0448C901E053A2598D0AA1CC',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

