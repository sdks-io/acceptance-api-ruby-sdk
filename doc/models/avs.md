
# Avs

*This model accepts additional fields of type Object.*

## Structure

`Avs`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | AVS result code.<br><br>Returned by authorization service.<br><br>**Constraints**: *Maximum Length*: `1` |
| `code_raw` | `String` | Optional | AVS result code sent directly from the processor. Returned only when the processor returns this value.<br>**Important** Do not use this field to evaluate the result of AVS. Use for debugging purposes only.<br><br>Returned by authorization service.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
avs = Avs.new(
  code: 'code8',
  code_raw: 'codeRaw4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

