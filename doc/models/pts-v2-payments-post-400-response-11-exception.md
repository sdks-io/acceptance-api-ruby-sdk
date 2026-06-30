
# Pts V2 Payments Post 400 Response 11 Exception

*This model accepts additional fields of type Object.*

## Structure

`PtsV2PaymentsPost400Response11Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `submit_time_utc` | `String` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Visa Acceptance for all services. |
| `status` | `String` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- INVALID_REQUEST |
| `reason` | `String` | Optional | The reason of the status.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br>- DUPLICATE_REQUEST<br>- INVALID_CARD<br>- CARD_TYPE_NOT_ACCEPTED<br>- INVALID_MERCHANT_CONFIGURATION<br>- PROCESSOR_UNAVAILABLE<br>- INVALID_AMOUNT<br>- INVALID_CARD_TYPE<br>- INVALID_PAYMENT_ID<br>- NOT_SUPPORTED |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `details` | [`Array[Detail]`](../../doc/models/detail.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PtsV2PaymentsPost400Response11Exception => e
  puts "Caught PtsV2PaymentsPost400Response11Exception: #{e.message}"
end
```

