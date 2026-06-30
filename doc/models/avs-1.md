
# Avs 1

*This model accepts additional fields of type Object.*

## Structure

`Avs1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code_raw` | `String` | Optional | AVS result code sent directly from the processor. Returned only when the processor returns this value.<br>**Important** Do not use this field to evaluate the result of AVS. Use for debugging purposes only.<br><br>Returned by authorization service.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
avs1 = Avs1.new(
  code_raw: 'codeRaw8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

