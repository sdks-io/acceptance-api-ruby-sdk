
# Detail 15

*This model accepts additional fields of type Object.*

## Structure

`Detail15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `String` | Optional | This is the flattened JSON object field name/path that is either missing or invalid. |
| `message` | `String` | Optional | The detailed message related to the status and reason listed above. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
detail15 = Detail15.new(
  field: 'field8',
  message: 'message4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

