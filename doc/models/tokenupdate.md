
# Tokenupdate

*This model accepts additional fields of type Object.*

## Structure

`Tokenupdate`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status of the token update.<br><br>Possible value is:<br><br>- SUCCESS<br>- SERVER_ERROR<br>- INVALID_REQUEST |
| `reason` | `String` | Optional | The reason of the status.<br>Possible values:<br><br>- INVALID_DATA<br>- SYSTEM_ERROR<br>- MISSING_FIELD |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokenupdate = Tokenupdate.new(
  status: 'status6',
  reason: 'reason2',
  message: 'message8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

