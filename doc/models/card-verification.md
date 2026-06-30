
# Card Verification

*This model accepts additional fields of type Object.*

## Structure

`CardVerification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result_code` | `String` | Optional | CVN result code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `result_code_raw` | `String` | Optional | CVN result code sent directly from the processor. Returned only when the processor returns this value.<br><br>**Important** Do not use this field to evaluate the result of card verification. Use for debugging purposes only.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
card_verification = CardVerification.new(
  result_code: 'resultCode6',
  result_code_raw: 'resultCodeRaw2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

