
# Last

*This model accepts additional fields of type Object.*

## Structure

`Last`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the last page. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
last = Last.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/shipping-addresses?offset=0&limit=1',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

