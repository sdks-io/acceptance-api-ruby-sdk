
# Detail 27

*This model accepts additional fields of type Object.*

## Structure

`Detail27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | Possible reasons for the error.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
detail27 = Detail27.new(
  reason: 'reason4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

