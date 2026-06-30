
# Processor Information 16

*This model accepts additional fields of type Object.*

## Structure

`ProcessorInformation16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `approval_code` | `String` | Optional | Authorization code. Returned only when the processor returns this value.<br><br>The length of this value depends on your processor.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Authorization code that is returned by the processor.<br><br>Returned by PIN debit credit.<br><br>#### Elavon Encrypted Account Number Program<br><br>The returned value is OFFLINE.<br><br>#### TSYS Acquiring Solutions<br><br>The returned value for a successful zero amount authorization is 000000.<br><br>**Constraints**: *Maximum Length*: `6` |
| `response_code` | `String` | Optional | For most processors, this is the error message sent directly from the bank. Returned only when the processor<br>returns this value.<br><br>**Important** Do not use this field to evaluate the result of the authorization.<br><br>#### SEPA/BACS<br><br>Response code from the processor. Possible values: 00000–99999. See Appendix C,<br>"Reason Codes and Processor Response<br>Codes," on page 42.<br><br>#### PIN debit<br><br>Response value that is returned by the processor or bank.<br>**Important** Do not use this field to evaluate the results of the transaction request.<br><br>Returned by PIN debit credit, PIN debit purchase, and PIN debit reversal.<br><br>#### AIBMS<br><br>If this value is `08`, you can accept the transaction if the customer provides you with identification.<br><br>#### Atos<br><br>This value is the response code sent from Atos and it might also include the response code from the bank.<br>Format: `aa,bb` with the two values separated by a comma and where:<br><br>- `aa` is the two-digit error message from Atos.<br>- `bb` is the optional two-digit error message from the bank.<br><br>#### Comercio Latino<br><br>This value is the status code and the error or response code received from the processor separated by a colon.<br>Format: [status code]:E[error code] or [status code]:R[response code]<br>Example `2:R06`<br><br>#### JCN Gateway<br><br>Processor-defined detail error code. The associated response category code is in the `processorInformation.responseCategoryCode` field.<br>String (3)<br><br>**Constraints**: *Maximum Length*: `10` |
| `transaction_id` | `String` | Optional | Transaction ID assigned by the processor.<br><br>**Constraints**: *Maximum Length*: `255` |
| `response_details` | `String` | Optional | Response code indicating that creating the agreement failed<br><br>**Constraints**: *Maximum Length*: `60` |
| `reason_code` | `String` | Optional | Numeric value corresponding to the result of the request.<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processor_information16 = ProcessorInformation16.new(
  approval_code: 'approvalCode8',
  response_code: 'responseCode8',
  transaction_id: 'transactionId8',
  response_details: 'responseDetails8',
  reason_code: 'reasonCode2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

