
# Metadata

*This model accepts additional fields of type Object.*

## Structure

`Metadata`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creator` | `String` | Optional, Read-only | The creator of the Customer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
metadata = Metadata.new(
  creator: 'creator4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

