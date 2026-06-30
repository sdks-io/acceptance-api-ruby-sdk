
# Pts V1 Transaction Batches Get 400 Response 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`PtsV1TransactionBatchesGet400Response1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `error_information` | [`ErrorInformation2`](../../doc/models/error-information-2.md) | Optional | - |
| `submit_time_utc` | `String` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Visa Acceptance for all services. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PtsV1TransactionBatchesGet400Response1Exception => e
  puts "Caught PtsV1TransactionBatchesGet400Response1Exception: #{e.message}"
end
```

