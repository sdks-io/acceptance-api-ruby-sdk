
# Capture Options 2

*This model accepts additional fields of type Object.*

## Structure

`CaptureOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `capture_sequence_number` | `Integer` | Optional | Capture number when requesting multiple partial captures for one authorization.<br>Used along with `totalCaptureCount` to track which capture is being processed.<br><br>For example, the second of five captures would be passed to Visa Acceptance as:<br><br>- `captureSequenceNumber_ = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `total_capture_count` | `Integer` | Optional | Total number of captures when requesting multiple partial captures for one payment.<br>Used along with `captureSequenceNumber` field to track which capture is being processed.<br><br>For example, the second of five captures would be passed to Visa Acceptance as:<br><br>- `captureSequenceNumber = 2`, and<br>- `totalCaptureCount = 5`<br><br>**Constraints**: `>= 1`, `<= 99` |
| `is_final` | `String` | Optional | Indicates whether to release the authorization hold on the remaining funds.  <br>Possible Values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `notes` | `String` | Optional | An informational note about this settlement. Appears in both the payer's transaction history and the emails that the payer receives.<br><br>**Constraints**: *Maximum Length*: `255` |
| `reconciliation_id_alternate` | `String` | Optional | Used by Nike merchant to send 12 digit order number<br><br>**Constraints**: *Maximum Length*: `12` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capture_options2 = CaptureOptions2.new(
  capture_sequence_number: 99,
  total_capture_count: 38,
  is_final: 'isFinal2',
  notes: 'notes8',
  reconciliation_id_alternate: 'reconciliationIdAlternate2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

