
# Client Reference Information 11

*This model accepts additional fields of type Object.*

## Structure

`ClientReferenceInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Merchant-generated order reference or tracking number. It is recommended that you send a unique value for each<br>transaction so that you can perform meaningful searches for the transaction.<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>#### PIN Debit<br><br>Requests for PIN debit reversals need to use the same merchant reference number that was used in the transaction that is being<br>reversed.<br><br>Required field for all PIN Debit requests (purchase, credit, and reversal).<br><br>#### FDC Nashville Global<br><br>Certain circumstances can cause the processor to truncate this value to 15 or 17 characters for Level II and Level III processing, which can cause a discrepancy between the value you submit and the value included in some processor reports.<br><br>**Constraints**: *Maximum Length*: `50` |
| `submit_local_date_time` | `String` | Optional | Date and time at your physical location.<br><br>Format: `YYYYMMDDhhmmss`, where YYYY = year, MM = month, DD = day, hh = hour, mm = minutes ss = seconds<br><br>#### PIN Debit<br><br>Optional field for PIN Debit purchase and credit requests.<br><br>**Constraints**: *Maximum Length*: `14` |
| `owner_merchant_id` | `String` | Optional | Merchant ID that was used to create the subscription or customer profile for which the service was requested.<br><br>If your Visa Acceptance account is enabled for Recurring Billing, this field is returned only if you are using<br>subscription sharing and if your merchant ID is in the same merchant ID pool as the owner merchant ID.<br><br>If your Visa Acceptance account is enabled for Payment Tokenization, this field is returned only if you are using<br>profile sharing and if your merchant ID is in the same merchant ID pool as the owner merchant ID. |
| `return_reconciliation_id` | `String` | Optional | A new ID which is created for refund |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
client_reference_information11 = ClientReferenceInformation11.new(
  code: 'code0',
  submit_local_date_time: 'submitLocalDateTime4',
  owner_merchant_id: 'ownerMerchantId8',
  return_reconciliation_id: 'returnReconciliationId4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

