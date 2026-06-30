
# Detail 40

*This model accepts additional fields of type Object.*

## Structure

`Detail40`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional, Read-only | The name of the field that caused the error. |
| `location` | `String` | Optional, Read-only | The location of the field that caused the error. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
detail40 = Detail40.new(
  name: 'name0',
  location: 'location4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

