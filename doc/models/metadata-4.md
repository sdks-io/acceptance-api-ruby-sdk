
# Metadata 4

*This model accepts additional fields of type Object.*

## Structure

`Metadata4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creator` | `String` | Optional, Read-only | The creator of the Shipping Address. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
metadata4 = Metadata4.new(
  creator: 'creator4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

