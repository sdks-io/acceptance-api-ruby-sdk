
# Decision

*This model accepts additional fields of type Object.*

## Structure

`Decision`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- `ACCEPTED`<br>- `REJECTED`<br>- `PENDING_REVIEW`<br>- `DECLINED`<br>- `PENDING_AUTHENTICATION`<br>- `INVALID_REQUEST`<br>- `AUTHENTICATION_FAILED`<br>- `CHALLENGE` |
| `reason` | `String` | Optional | The reason of the status.<br><br>Possible values:<br><br>- `EXPIRED_CARD`<br>- `SCORE_EXCEEDS_THRESHOLD`<br>- `DECISION_PROFILE_REVIEW`<br>- `DECISION_PROFILE_REJECT`<br>- `CONSUMER_AUTHENTICATION_REQUIRED`<br>- `INVALID_MERCHANT_CONFIGURATION`<br>- `CONSUMER_AUTHENTICATION_FAILED`<br>- `DECISION_PROFILE_CHALLENGE`<br>- `CUSTOMER_WATCHLIST_MATCH`<br>- `ADDRESS_COUNTRY_WATCHLIST_MATCH`<br>- `EMAIL_COUNTRY_WATCHLIST_MATCH`<br>- `IP_COUNTRY_WATCHLIST_MATCH` |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
decision = Decision.new(
  status: 'status4',
  reason: 'reason8',
  message: 'message2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

