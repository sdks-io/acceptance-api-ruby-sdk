# Transaction Details

```ruby
transaction_details_api = client.transaction_details
```

## Class Name

`TransactionDetailsApi`


# Get Transaction

Include the Request ID in the GET request to retrieve the transaction details.

```ruby
def get_transaction(id)
```

## Authentication

This endpoint requires [BearerAuth](../../doc/auth/custom-header-signature.md) **AND** [Accept](../../doc/auth/custom-header-signature-1.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Template, Required | Request ID. |

## Response Type

**200**: Successful response.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TssV2TransactionsGet200Response`](../../doc/models/tss-v2-transactions-get-200-response.md).

## Example Usage

```ruby
id = 'id0'

result = transaction_details_api.get_transaction(id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | The specified resource not found in the system. | `APIException` |
| 500 | Unexpected server error | `APIException` |

