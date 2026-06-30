
# Detail 66

*This model accepts additional fields of type Object.*

## Structure

`Detail66`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | `String` | Optional | - |
| `message` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
detail66 = Detail66.new(
  location: 'location2',
  message: 'message8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

