
# Prev

*This model accepts additional fields of type Object.*

## Structure

`Prev`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the previous page. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
prev = Prev.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/shipping-addresses?offset=0&limit=1',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

