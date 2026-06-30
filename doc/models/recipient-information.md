
# Recipient Information

*This model accepts additional fields of type Object.*

## Structure

`RecipientInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | Identifier for the recipient’s account.<br>This field is applicable for AFT transactions.<br><br>**Constraints**: *Maximum Length*: `50` |
| `account_type` | `String` | Optional | Identifies the recipient’s account type.<br>This field is applicable for AFT transactions.<br><br>Valid values are:<br><br>- `00` for Other<br>- `01` for Routing Transit Number (RTN) + Bank Account Number (BAN)<br>- `02` for International Bank Account Number (IBAN)<br>- `03` for Card Account<br>- `06` for Bank Account Number (BAN) + Bank Identification Code (BIC), also known as a SWIFT code<br><br>**Constraints**: *Maximum Length*: `2` |
| `first_name` | `String` | Optional | First name of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `middle_name` | `String` | Optional | Middle name of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `last_name` | `String` | Optional | Last name of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `address_1` | `String` | Optional | The street address of the recipient<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | The state or province of the recipient.<br>This field is applicable for AFT transactions when the recipient country is US or CA. Else it is optional.<br><br>Must be a two character value<br><br>**Constraints**: *Maximum Length*: `2` |
| `postal_code` | `String` | Optional | Partial postal code for the recipient’s address. For example, if the postal code is **NN5 7SG**, the value for<br>this field should be the first part of the postal code: **NN5**. This field is a _pass-through_, which means that<br>Visa Acceptance does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, Visa Acceptance does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `10` |
| `country` | `String` | Optional | The country associated with the address of the recipient.<br>This field is applicable for AFT and OCT transactions.<br><br>Must be a two character ISO country code.<br>For example, see [ISO Country Code](<br><br>**Constraints**: *Maximum Length*: `2` |
| `date_of_birth` | `String` | Optional | Recipient’s date of birth. **Format**: `YYYYMMDD`.<br><br>This field is a `pass-through`, which means that Visa Acceptance ensures that the value is eight numeric characters<br>but otherwise does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, Visa Acceptance does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `8` |
| `beneficiary_id` | `String` | Optional | Only for e-wallets: ID, username, hash or anything uniquely identifying<br>the ultimate beneficiary.<br><br>**Constraints**: *Maximum Length*: `255` |
| `beneficiary_name` | `String` | Optional | Only for e-wallets: The ultimate beneficiary’s full name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `beneficiary_address` | `String` | Optional | Only for e-wallets: The ultimate beneficiary’s street address (street,<br>zip code, city), excluding the country. Example: “Main street 1, 12345,<br>Barcelona<br><br>**Constraints**: *Maximum Length*: `255` |
| `alias_name` | `String` | Optional | Account owner alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `nationality` | `String` | Optional | Account Owner Nationality<br><br>**Constraints**: *Maximum Length*: `10` |
| `country_of_birth` | `String` | Optional | Account Owner Country of Birth<br><br>**Constraints**: *Maximum Length*: `10` |
| `occupation` | `String` | Optional | Account Owner Occupation<br><br>**Constraints**: *Maximum Length*: `50` |
| `email` | `String` | Optional | Account Owner email address<br><br>**Constraints**: *Maximum Length*: `150` |
| `locality` | `String` | Optional | The city of the recipient.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `25` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recipient_information = RecipientInformation.new(
  account_id: 'accountId8',
  account_type: 'accountType8',
  first_name: 'firstName6',
  middle_name: 'middleName6',
  last_name: 'lastName2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

