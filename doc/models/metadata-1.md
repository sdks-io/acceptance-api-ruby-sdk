
# Metadata 1

*This model accepts additional fields of type Object.*

## Structure

`Metadata1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `creator` | `String` | Optional, Read-only | The creator of the Payment Instrument. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
metadata1 = Metadata1.new(
  creator: 'creator4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

