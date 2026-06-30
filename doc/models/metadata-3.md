
# Metadata 3

*This model accepts additional fields of type Object.*

## Structure

`Metadata3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creator` | `String` | Optional, Read-only | The creator of the Instrument Identifier. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
metadata3 = Metadata3.new(
  creator: 'creator4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

