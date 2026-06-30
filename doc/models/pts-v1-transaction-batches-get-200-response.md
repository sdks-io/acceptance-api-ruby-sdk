
# Pts V1 Transaction Batches Get 200 Response

*This model accepts additional fields of type Object.*

## Structure

`PtsV1TransactionBatchesGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction_batches` | [`Array[TransactionBatch]`](../../doc/models/transaction-batch.md) | Optional | - |
| `links` | [`Links13`](../../doc/models/links-13.md) | Optional | - |
| `submit_time_utc` | `String` | Optional | Time of request in UTC. Format: `YYYY-MM-DDThh:mm:ssZ`<br>**Example** `2016-08-11T22:47:57Z` equals August 11, 2016, at 22:47:57 (10:47:57 p.m.).<br>The `T` separates the date and the time. The `Z` indicates UTC.<br><br>Returned by Visa Acceptance for all services. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
pts_v1_transaction_batches_get200_response = PtsV1TransactionBatchesGet200Response.new(
  transaction_batches: [
    TransactionBatch.new(
      id: 'id0',
      upload_date: 'uploadDate2',
      completion_date: 'completionDate0',
      transaction_count: 94,
      accepted_transaction_count: 38,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  links: Links13.new(
    mself: Self13.new(
      href: 'href0',
      method: 'method8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  submit_time_utc: 'submitTimeUtc0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

