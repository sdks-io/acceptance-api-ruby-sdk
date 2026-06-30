
# Processing Information 25

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation25`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processing_instruction` | `String` | Optional | The instruction to process an order.<br><br>- default value: 'NO_INSTRUCTION'<br>- 'ORDER_SAVED_EXPLICITLY'<br><br>**Constraints**: *Maximum Length*: `36` |
| `authorization_options` | [`AuthorizationOptions5`](../../doc/models/authorization-options-5.md) | Optional | - |
| `action_list` | `Array[String]` | Optional | Array of actions (one or more) to be included in the order to invoke bundled services along with order.<br>Possible values:<br><br>- `AP_ORDER`: Use this when Alternative Payment Order service is requested. |
| `high_risk_transaction_flag` | `String` | Optional | Indicates if the transaction is flagged as high risk. |
| `transaction_retry` | `String` | Optional | Indicates if the transaction is a retry. |
| `last_one_hr_transaction_count` | `String` | Optional | The number of transactions in the last one hour. |
| `last_one_day_transaction_count` | `String` | Optional | The number of transactions in the last one day. |
| `last_three_months_txn_count` | `String` | Optional | The number of transactions in the last three months. |
| `total_transaction_count` | `String` | Optional | The total number of transactions. |
| `pin_verification` | `String` | Optional | Indicates if PIN verification is required. |
| `face_id_verification` | `String` | Optional | Indicates if face ID verification is required. |
| `user_passed_verification` | `String` | Optional | Indicates if the user passed verification. |
| `ip_address` | `String` | Optional | The IP address of the user. |
| `transaction_date` | `String` | Optional | The date of the transaction. |
| `tangible` | `String` | Optional | Indicates if the transaction involves tangible goods. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information25 = ProcessingInformation25.new(
  processing_instruction: 'processingInstruction2',
  authorization_options: AuthorizationOptions5.new(
    auth_type: 'authType2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  action_list: [
    'actionList3'
  ],
  high_risk_transaction_flag: 'highRiskTransactionFlag2',
  transaction_retry: 'transactionRetry2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

