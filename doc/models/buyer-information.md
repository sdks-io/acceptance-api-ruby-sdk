
# Buyer Information

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_customer_id` | `String` | Optional | Your identifier for the customer.<br><br>When a subscription or customer profile is being created, the maximum length for this field for most processors is 30. Otherwise, the maximum length is 100.<br><br>#### Comercio Latino<br><br>For recurring payments in Mexico, the value is the customer’s contract number.<br>Note Before you request the authorization, you must inform the issuer of the customer contract numbers that will be used for recurring transactions.<br><br>#### Worldpay VAP<br><br>For a follow-on credit with Worldpay VAP, Visa Acceptance checks the following locations, in the order<br>given, for a customer account ID value and uses the first value it finds:<br><br>1. `customer_account_id` value in the follow-on credit request<br>2. Customer account ID value that was used for the capture that is being credited<br>3. Customer account ID value that was used for the original authorization<br>   If a customer account ID value cannot be found in any of these locations, then no value is used.<br><br>**Constraints**: *Maximum Length*: `100` |
| `date_of_birth` | `String` | Optional | Recipient’s date of birth. **Format**: `YYYYMMDD`.<br><br>This field is a `pass-through`, which means that Visa Acceptance ensures that the value is eight numeric characters<br>but otherwise does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, Visa Acceptance does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `8` |
| `vat_registration_number` | `String` | Optional | Customer’s government-assigned tax identification number.<br><br>#### Tax Calculation<br><br>Optional for international and value added taxes only. Not applicable to U.S. and Canadian taxes.<br><br>**Constraints**: *Maximum Length*: `20` |
| `company_tax_id` | `String` | Optional | Company’s tax identifier. This is only used for eCheck service.<br><br>** TeleCheck **<br>Contact your TeleCheck representative to find out whether this field is required or optional.<br><br>** All Other Processors **<br>Not used.<br><br>**Constraints**: *Maximum Length*: `9` |
| `personal_identification` | [`Array[PersonalIdentification]`](../../doc/models/personal-identification.md) | Optional | - |
| `hashed_password` | `String` | Optional | The merchant's password that Visa Acceptance hashes and stores as a hashed password.<br><br>**Constraints**: *Maximum Length*: `100` |
| `gender` | `String` | Optional | Customer's gender. Possible values are F (female), M (male),O (other).<br><br>**Constraints**: *Maximum Length*: `3` |
| `language` | `String` | Optional | language setting of the user.<br>Supports 2-character language codes (e.g., en, fr) and 5-character locale values (e.g., en-US, fr-CA).<br><br>**Constraints**: *Maximum Length*: `5` |
| `note_to_seller` | `String` | Optional | Note to the recipient of the funds in this transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `mobile_phone` | `Integer` | Optional | Cardholder’s mobile phone number.<br>**Important** Required for Visa Secure transactions in Brazil.<br>Do not use this request field for any other types of transactions. |
| `wallet_id` | `String` | Optional | The one-time identification code of the Alipay wallet user.<br>It is scanned from the barcode that is shown by the mobile application.<br><br>**Constraints**: *Maximum Length*: `150` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information = BuyerInformation.new(
  merchant_customer_id: 'merchantCustomerId6',
  date_of_birth: 'dateOfBirth0',
  vat_registration_number: 'vatRegistrationNumber8',
  company_tax_id: 'companyTaxId6',
  personal_identification: [
    PersonalIdentification.new(
      type: 'type2',
      id: 'id8',
      issued_by: 'issuedBy6',
      verification_results: 'verificationResults0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PersonalIdentification.new(
      type: 'type2',
      id: 'id8',
      issued_by: 'issuedBy6',
      verification_results: 'verificationResults0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PersonalIdentification.new(
      type: 'type2',
      id: 'id8',
      issued_by: 'issuedBy6',
      verification_results: 'verificationResults0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

