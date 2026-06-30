
# Capture 1

*This model accepts additional fields of type Object.*

## Structure

`Capture1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- PENDING<br>- TRANSMITTED (Only for Online Capture enabled merchants) |
| `reason` | `String` | Optional | The reason of the status.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br>- DUPLICATE_REQUEST<br>- INVALID_MERCHANT_CONFIGURATION<br>- EXCEEDS_AUTH_AMOUNT<br>- AUTH_ALREADY_REVERSED<br>- TRANSACTION_ALREADY_SETTLED<br>- INVALID_AMOUNT<br>- MISSING_AUTH<br>- TRANSACTION_ALREADY_REVERSED_OR_SETTLED<br>- NOT_SUPPORTED |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
capture1 = Capture1.new(
  status: 'status0',
  reason: 'reason6',
  message: 'message2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

