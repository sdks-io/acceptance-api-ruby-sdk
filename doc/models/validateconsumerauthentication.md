
# Validateconsumerauthentication

*This model accepts additional fields of type Object.*

## Structure

`Validateconsumerauthentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status for payerAuthentication 201 enroll and validate calls. Possible values are:<br><br>- `AUTHENTICATION_SUCCESSFUL`<br>- `PENDING_AUTHENTICATION`<br>- `AUTHENTICATION_FAILED` |
| `reason` | `String` | Optional | The reason of the status. Possible values are:<br><br>- `INVALID_MERCHANT_CONFIGURATION`<br>- `CONSUMER_AUTHENTICATION_REQUIRED`<br>- `CONSUMER_AUTHENTICATION_FAILED`<br>- `AUTHENTICATION_FAILED` |
| `message` | `String` | Optional | The message describing the reason of the status. Value is:<br><br>- Encountered a Payer Authentication problem. Payer could not be authenticated. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
validateconsumerauthentication = Validateconsumerauthentication.new(
  status: 'status2',
  reason: 'reason8',
  message: 'message4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

