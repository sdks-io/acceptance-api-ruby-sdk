
# Bill to 1

*This model accepts additional fields of type Object.*

## Structure

`BillTo1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | - |
| `last_name` | `String` | Optional | - |
| `address_1` | `String` | Optional | First line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Second line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | City of the billing address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `postal_code` | `String` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br>Example: 12345-6789<br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space]<br>[numeric][alpha][numeric]<br>Example: A1B 2C3<br><br>**Constraints**: *Maximum Length*: `10` |
| `administrative_area` | `String` | Optional | State or province of the billing address. Use the State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `60` |
| `country` | `String` | Optional | Country of the billing address. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `email` | `String` | Optional | Email address of the customer.<br><br>**Constraints**: *Maximum Length*: `256` |
| `alternate_phone_number_verification_status` | `String` | Optional | #### Visa Platform Connect<br><br>Contains one of the following values that will identify the phone number result code in the account verification response message:<br><br>'VERIFIED' - Customer verified<br><br>'UNVERIFIED' - Customer not verified<br><br>'FAILED' - Customer verification failed<br><br>**Constraints**: *Maximum Length*: `15` |
| `alternate_email_verification_status` | `String` | Optional | #### Visa Platform Connect<br><br>Contains one of the following values that will identify the phone number result code in the account verification response message:<br><br>'VERIFIED' - Customer verified<br><br>'UNVERIFIED' - Customer not verified<br><br>'FAILED' - Customer verification failed<br><br>**Constraints**: *Maximum Length*: `15` |
| `phone_number` | `String` | Optional | Customer’s phone number.<br><br>It is recommended that you include the country code when the order is from outside the U.S.<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### Visa Acceptance through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. Visa Acceptance through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent Visa Acceptance through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, Visa Acceptance through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Optional field.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `15` |
| `name_suffix` | `String` | Optional | Customer’s name suffix.<br><br>**Constraints**: *Maximum Length*: `60` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to1 = BillTo1.new(
  first_name: 'firstName6',
  last_name: 'lastName2',
  address1: 'address16',
  address2: 'address20',
  locality: 'locality2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

