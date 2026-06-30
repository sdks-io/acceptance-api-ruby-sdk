
# Refund Options

*This model accepts additional fields of type Object.*

## Structure

`RefundOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | The reason for the refund. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
refund_options = RefundOptions.new(
  reason: 'reason0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

