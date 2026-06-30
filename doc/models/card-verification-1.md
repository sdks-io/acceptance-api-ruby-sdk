
# Card Verification 1

*This model accepts additional fields of type Object.*

## Structure

`CardVerification1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `result_code` | `String` | Optional | CVN result code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
card_verification1 = CardVerification1.new(
  result_code: 'resultCode4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

