
# Merchant Information 11

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor6`](../../doc/models/merchant-descriptor-6.md) | Optional | - |
| `category_code` | `Integer` | Optional | The value for this field is a four-digit number that the payment card industry uses to classify<br>merchants into market segments. A payment card company assigned one or more of these values to your business when you started<br>accepting the payment card company’s cards. When you do not include this field in your request, Visa Acceptance uses the value in your<br>Visa Acceptance account.<br><br>#### Visa Acceptance through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR4<br>- Position: 150-153<br>- Field: Merchant Category Code<br><br>**Constraints**: `<= 9999` |
| `administrative_area` | `String` | Optional | The state where the merchant is located.<br><br>#### PIN debit<br><br>State code or region code for your business. Use the Use the [State, Province, and Territory Codes for the United States and Canada]( This value might be displayed on the cardholder’s statement.<br><br>When you do not include this value in your PIN debit request, the merchant name from your account is used.<br>**Important** This value must consist of English characters.<br><br>**Note** This field is supported only for businesses located in the U.S. or Canada.<br><br>Optional field for PIN debit credit or PIN debit purchase. |
| `transaction_local_date_time` | `String` | Optional | Date and time at your physical location.<br><br>Format: `YYYYMMDDhhmmss`, where:<br><br>- `YYYY` = year<br>- `MM` = month<br>- `DD` = day<br>- `hh` = hour<br>- `mm` = minutes<br>- `ss` = seconds<br><br>#### Used by<br><br>**Authorization**<br>Required for these processors:<br><br>- American Express Direct                                                                                                                                                                                                                                                                                                                         - American Express Direct<br>- Credit Mutuel-CIC<br>- FDC Nashville Global<br>- SIX<br><br>Optional for all other processors.<br><br>**Constraints**: *Maximum Length*: `14` |
| `cancel_url` | `String` | Optional | URL to which the customer is directed if they fail to sign the mandate.<br><br>#### SEPA<br><br>Required for Create Mandate and Update Mandate<br><br>#### BACS<br><br>Required for Create Mandate<br><br>**Constraints**: *Maximum Length*: `255` |
| `success_url` | `String` | Optional | URL to which the customer is directed if they fail to sign the mandate.<br><br>#### SEPA<br><br>Required for Create Mandate and Update Mandate<br><br>#### BACS<br><br>Required for Create Mandate<br><br>**Constraints**: *Maximum Length*: `255` |
| `failure_url` | `String` | Optional | URL to which the customer is directed if they fail to sign the mandate.<br><br>#### SEPA<br><br>Required for Create Mandate and Update Mandate<br><br>#### BACS<br><br>Required for Create Mandate<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information11 = MerchantInformation11.new(
  merchant_descriptor: MerchantDescriptor6.new(
    postal_code: 'postalCode4',
    contact: 'contact0',
    locality: 'locality2',
    name: 'name2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  category_code: 8999,
  administrative_area: 'administrativeArea8',
  transaction_local_date_time: 'transactionLocalDateTime6',
  cancel_url: 'cancelUrl0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

