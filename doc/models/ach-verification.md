
# Ach Verification

*This model accepts additional fields of type Object.*

## Structure

`AchVerification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result_code` | `String` | Optional | Results from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `2` |
| `result_code_raw` | `String` | Optional | Raw results from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ach_verification = AchVerification.new(
  result_code: 'resultCode0',
  result_code_raw: 'resultCodeRaw8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

