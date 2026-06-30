
# Self 65

*This model accepts additional fields of type Object.*

## Structure

`Self65`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the current page. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self65 = Self65.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/shipping-addresses?offset=0&limit=1',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

