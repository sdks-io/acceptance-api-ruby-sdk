
# Error Information 1

*This model accepts additional fields of type Object.*

## Structure

`ErrorInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | The reason of the status.<br><br>Possible values:<br><br>- AVS_FAILED<br>- CONTACT_PROCESSOR<br>- EXPIRED_CARD<br>- PROCESSOR_DECLINED<br>- INSUFFICIENT_FUND<br>- STOLEN_LOST_CARD<br>- ISSUER_UNAVAILABLE<br>- UNAUTHORIZED_CARD<br>- CVN_NOT_MATCH<br>- EXCEEDS_CREDIT_LIMIT<br>- INVALID_CVN<br>- BLOCKED_BY_CARDHOLDER<br>- BLACKLISTED_CUSTOMER<br>- SUSPENDED_ACCOUNT<br>- PAYMENT_REFUSED<br>- CV_FAILED<br>- INVALID_ACCOUNT<br>- GENERAL_DECLINE<br>- INVALID_MERCHANT_CONFIGURATION<br>- DECISION_PROFILE_REJECT<br>- SCORE_EXCEEDS_THRESHOLD<br>- CONSUMER_AUTHENTICATION_REQUIRED<br>- ALLOWABLE_PIN_RETRIES_EXCEEDED<br>- PROCESSOR_ERROR |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `details` | [`Array[Detail]`](../../doc/models/detail.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
error_information1 = ErrorInformation1.new(
  reason: 'reason2',
  message: 'message8',
  details: [
    Detail.new(
      field: 'field4',
      reason: 'reason6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

