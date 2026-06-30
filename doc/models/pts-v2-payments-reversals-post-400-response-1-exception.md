
# Pts V2 Payments Reversals Post 400 Response 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`PtsV2PaymentsReversalsPost400Response1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `submit_time_utc` | `String` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Visa Acceptance for all services. |
| `status` | `String` | Optional | The status of the submitted transaction.<br><br>Possible values:<br><br>- INVALID_REQUEST |
| `reason` | `String` | Optional | The reason of the status.<br><br>Possible values:<br><br>- MISSING_FIELD<br>- INVALID_DATA<br>- DUPLICATE_REQUEST<br>- INVALID_MERCHANT_CONFIGURATION<br>- PROCESSOR_UNAVAILABLE<br>- AUTH_ALREADY_REVERSED<br>- TRANSACTION_ALREADY_SETTLED<br>- INVALID_AMOUNT<br>- MISSING_AUTH<br>- TRANSACTION_ALREADY_REVERSED_OR_SETTLED<br>- NOT_SUPPORTED |
| `message` | `String` | Optional | The detail message related to the status and reason listed above. |
| `details` | [`Array[Detail]`](../../doc/models/detail.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PtsV2PaymentsReversalsPost400Response1Exception => e
  puts "Caught PtsV2PaymentsReversalsPost400Response1Exception: #{e.message}"
end
```

