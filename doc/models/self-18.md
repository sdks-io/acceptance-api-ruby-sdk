
# Self 18

*This model accepts additional fields of type Object.*

## Structure

`Self18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Customer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self18 = Self18.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

