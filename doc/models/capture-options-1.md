
# Capture Options 1

*This model accepts additional fields of type Object.*

## Structure

`CaptureOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `final_capture` | `String` | Optional | Indicates whether you can make additional captures against the authorized payment.<br>Set to true if you do not intend to capture additional payments against the authorization.<br>Set to false if you intend to capture additional payments<br>Possible Values:<br><br>- `true`<br>- `false`<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capture_options1 = CaptureOptions1.new(
  final_capture: 'finalCapture6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

