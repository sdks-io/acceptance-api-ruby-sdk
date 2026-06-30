
# Initiator

*This model accepts additional fields of type Object.*

## Structure

`Initiator`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | This field indicates whether the transaction is a merchant-initiated transaction or customer-initiated transaction.<br><br>Valid values:<br><br>- **customer**<br>- **merchant** |
| `credential_stored_on_file` | `TrueClass \| FalseClass` | Optional | Indicates to the issuing bank two things:<br><br>- The merchant has received consent from the cardholder to store their card details on file<br>- The merchant wants the issuing bank to check out the card details before the merchant initiates their first transaction for this cardholder.<br>  The purpose of the merchant-initiated transaction is to ensure that the cardholder’s credentials are valid (that the card is not stolen or has restrictions) and that the card details are good to be stored on the merchant’s file for future transactions.<br><br>Valid values:<br><br>- `true` means merchant will use this transaction to store payment credentials for follow-up merchant-initiated transactions.<br>- `false` means merchant will not use this transaction to store payment credentials for follow-up merchant-initiated transactions.<br><br>**NOTE:** The value for this field does not correspond to any data in the TC 33 capture file5.<br><br>This field is supported only for Visa transactions on Visa Acceptance through VisaNet. |
| `stored_credential_used` | `TrueClass \| FalseClass` | Optional | Indicates to an issuing bank whether a merchant-initiated transaction came from a card that was already stored on file.<br><br>Possible values:<br><br>- **true** means the merchant-initiated transaction came from a card that was already stored on file.<br>- **false**  means the merchant-initiated transaction came from a card that was not stored on file. |
| `merchant_initiated_transaction` | [`MerchantInitiatedTransaction`](../../doc/models/merchant-initiated-transaction.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
initiator = Initiator.new(
  type: 'type4',
  credential_stored_on_file: false,
  stored_credential_used: false,
  merchant_initiated_transaction: MerchantInitiatedTransaction.new(
    reason: 'reason4',
    previous_transaction_id: 'previousTransactionId8',
    original_authorized_amount: 'originalAuthorizedAmount2',
    agreement_id: 'agreementId2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

