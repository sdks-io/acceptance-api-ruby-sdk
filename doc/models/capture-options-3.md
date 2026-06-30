
# Capture Options 3

*This model accepts additional fields of type Object.*

## Structure

`CaptureOptions3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total_capture_count` | `Integer` | Optional | Total number of captures when requesting multiple partial captures for one payment.<br>Used along with `captureSequenceNumber` field to track which capture is being processed.<br><br>For example, the second of five captures would be passed to Visa Acceptance as:<br><br>- `captureSequenceNumber = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `capture_sequence_number` | `Integer` | Optional | Capture number when requesting multiple partial captures for one authorization.<br>Used along with `totalCaptureCount` to track which capture is being processed.<br><br>For example, the second of five captures would be passed to Visa Acceptance as:<br><br>- `captureSequenceNumber_ = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capture_options3 = CaptureOptions3.new(
  total_capture_count: 99,
  capture_sequence_number: 99,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

