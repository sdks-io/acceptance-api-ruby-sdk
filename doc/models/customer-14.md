
# Customer 14

*This model accepts additional fields of type Object.*

## Structure

`Customer14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Customer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer14 = Customer14.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

