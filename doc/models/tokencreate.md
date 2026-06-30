
# Tokencreate

*This model accepts additional fields of type Object.*

## Structure

`Tokencreate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status of the token create.<br><br>Possible value is:<br><br>- SUCCESS<br>- SERVER_ERROR<br>- INVALID_REQUEST |
| `reason` | `String` | Optional | The reason of the status.<br><br>Possible values:<br><br>- INVALID_DATA<br>- SYSTEM_ERROR<br>- MISSING_FIELD |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokencreate = Tokencreate.new(
  status: 'status2',
  reason: 'reason8',
  message: 'message6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

