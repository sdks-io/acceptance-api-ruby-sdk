
# Score 1

*This model accepts additional fields of type Object.*

## Structure

`Score1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `factor_codes` | `Array[String]` | Optional | Array of factor codes. |
| `result` | `Integer` | Optional | The description for this field is not available. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
score1 = Score1.new(
  factor_codes: [
    'factorCodes8',
    'factorCodes9',
    'factorCodes0'
  ],
  result: 76,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

