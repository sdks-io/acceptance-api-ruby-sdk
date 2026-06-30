# Transaction Batches

Get a list of batch files or details of Individual file processed through the Offline Transaction Submission Services.

```ruby
transaction_batches_api = client.transaction_batches
```

## Class Name

`TransactionBatchesApi`

## Methods

* [Get Transaction Batches](../../doc/controllers/transaction-batches.md#get-transaction-batches)
* [Get Transaction Batch Id](../../doc/controllers/transaction-batches.md#get-transaction-batch-id)
* [Get Transaction Batch Details](../../doc/controllers/transaction-batches.md#get-transaction-batch-details)


# Get Transaction Batches

Provide the date and time search range to get a list of Batch Files ready for settlement

```ruby
def get_transaction_batches(start_time,
                            end_time)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `start_time` | `DateTime` | Query, Required | Valid report Start Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |
| `end_time` | `DateTime` | Query, Required | Valid report End Time in **ISO 8601 format**<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](<br><br>**Example date format:**<br><br>- yyyy-MM-dd'T'HH:mm:ss.SSSZZ |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV1TransactionBatchesGet200Response`](../../doc/models/pts-v1-transaction-batches-get-200-response.md).

## Example Usage

```ruby
start_time = DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z')

end_time = DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z')

result = transaction_batches_api.get_transaction_batches(
  start_time,
  end_time
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`PtsV1TransactionBatchesGet400Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-400-response-1-exception.md) |
| 401 | Not Authorized | [`PtsV1TransactionBatchesGet401Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-401-response-1-exception.md) |
| 403 | No Authenticated | [`PtsV1TransactionBatchesGet403Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-403-response-1-exception.md) |
| 404 | No Reports Found | [`PtsV1TransactionBatchesGet404Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-404-response-1-exception.md) |
| 500 | Bad Gateway | [`PtsV1TransactionBatchesGet500Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-500-response-1-exception.md) |


# Get Transaction Batch Id

This API provides details like upload date, completion date, transaction count and accepted and rejected transaction count of the individual batch file using the batch id

```ruby
def get_transaction_batch_id(id)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The batch id assigned for the template. |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PtsV1TransactionBatchesIdGet200Response`](../../doc/models/pts-v1-transaction-batches-id-get-200-response.md).

## Example Usage

```ruby
id = 'id0'

result = transaction_batches_api.get_transaction_batch_id(id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`PtsV1TransactionBatchesGet400Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-400-response-1-exception.md) |
| 401 | Not Authorized | [`PtsV1TransactionBatchesGet401Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-401-response-1-exception.md) |
| 403 | No Authenticated | [`PtsV1TransactionBatchesGet403Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-403-response-1-exception.md) |
| 404 | No Reports Found | [`PtsV1TransactionBatchesGet404Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-404-response-1-exception.md) |
| 502 | Bad Gateway | [`PtsV1TransactionBatchesGet502Response1Exception`](../../doc/models/pts-v1-transaction-batches-get-502-response-1-exception.md) |


# Get Transaction Batch Details

Provides real-time detailed status information about the transactions that you previously uploaded in the Business Center or processed with the Offline Transaction File Submission service.

```ruby
def get_transaction_batch_details(id,
                                  upload_date: nil,
                                  status: nil)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | The batch id assigned for the template. |
| `upload_date` | `Date` | Query, Optional | Date in which the original batch file was uploaded. Date must be in ISO-8601 format.<br>Please refer the following link to know more about ISO 8601 format.[Rfc Date Format](<br>**Example date format:**<br><br>- yyyy-MM-dd |
| `status` | `String` | Query, Optional | Allows you to filter by rejected response.<br><br>Valid values:<br><br>- Rejected |

## Response Type

**200**: OK

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
id = 'id0'

result = transaction_batches_api.get_transaction_batch_details(id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | `APIException` |
| 401 | Not Authorized | `APIException` |
| 403 | No Authenticated | `APIException` |
| 404 | No Reports Found | `APIException` |
| 502 | Bad Gateway | `APIException` |

