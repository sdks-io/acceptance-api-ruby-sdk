
# Embedded Actions 1

*This model accepts additional fields of type Object.*

## Structure

`EmbeddedActions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ap_capture` | [`ApCapture`](../../doc/models/ap-capture.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded_actions1 = EmbeddedActions1.new(
  ap_capture: ApCapture.new(
    reason: 'reason2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

