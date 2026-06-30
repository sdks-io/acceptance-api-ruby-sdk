
# Transaction Batch

*This model accepts additional fields of type Object.*

## Structure

`TransactionBatch`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier assigned to the batch file.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `8`, *Pattern*: `^[a-zA-Z0-9_+-]*$` |
| `upload_date` | `String` | Optional | Date when the batch template was update. |
| `completion_date` | `String` | Optional | The date when the batch template processing completed. |
| `transaction_count` | `Integer` | Optional | Number of transactions in the transaction. |
| `accepted_transaction_count` | `Integer` | Optional | Number of transactions accepted. |
| `rejected_transaction_count` | `String` | Optional | Number of transactions rejected. |
| `status` | `String` | Optional | The status of you batch template processing. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction_batch = TransactionBatch.new(
  id: 'psy8s1d',
  upload_date: '2018-01-01',
  completion_date: '2018-01-01',
  transaction_count: 7534,
  accepted_transaction_count: 50013,
  rejected_transaction_count: '2508',
  status: 'Completed',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

