
# Detail

*This model accepts additional fields of type Object.*

## Structure

`Detail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `field` | `String` | Optional | This is the flattened JSON object field name/path that is either missing or invalid. |
| `reason` | `String` | Optional | Possible reasons for the error.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
detail = Detail.new(
  field: 'field0',
  reason: 'reason8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

