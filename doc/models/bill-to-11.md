
# Bill to 11

*This model accepts additional fields of type Object.*

## Structure

`BillTo11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `String` | Optional | Title.<br><br>**Constraints**: *Maximum Length*: `60` |
| `first_name` | `String` | Optional | Customer’s first name. This name must be the same as the name on the card.<br><br>**Important** It is your responsibility to determine whether a field is required for the transaction you are requesting.<br><br>#### SEPA<br><br>Required for Create Mandate and Import Mandate<br><br>#### BACS<br><br>Required for Import Mandate<br><br>#### Visa Acceptance Latin American Processing<br><br>**Important** For an authorization request, Visa Acceptance Latin American Processing concatenates `orderInformation.billTo.firstName` and `orderInformation.billTo.lastName`. If the concatenated value exceeds 30 characters, Visa Acceptance Latin American Processing declines the authorization request.\<br>**Note** Visa Acceptance Latin American Processing is the name of a specific processing connection that Visa Acceptance supports. In the Visa Acceptance API documentation, Visa Acceptance Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called _Visa Acceptance Latin American Processing_. It is not for any other Latin American processors that Visa Acceptance supports.<br><br>#### Visa Acceptance through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. Visa Acceptance through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent Visa Acceptance through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, Visa Acceptance through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Required when `processingInformation.billPaymentOptions.billPayment=true` and `pointOfSaleInformation.entryMode=keyed`.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `60` |
| `middle_name` | `String` | Optional | Customer’s middle name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Customer’s last name. This name must be the same as the name on the card.<br><br>**Important** It is your responsibility to determine whether a field is required for the transaction you are requesting.<br><br>#### SEPA<br><br>Required for Create Mandate and Import Mandate<br><br>#### BACS<br><br>Required for Import Mandate<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### Visa Acceptance Latin American Processing<br><br>**Important** For an authorization request, Visa Acceptance Latin American Processing concatenates `orderInformation.billTo.firstName` and `orderInformation.billTo.lastName`. If the concatenated value exceeds 30 characters, Visa Acceptance Latin American Processing declines the authorization request.\<br>**Note** Visa Acceptance Latin American Processing is the name of a specific processing connection that Visa Acceptance supports. In the Visa Acceptance API documentation, Visa Acceptance Latin American Processing does not refer to the general topic of processing in Latin America. The information in this field description is for the specific processing connection called Visa Acceptance Latin American Processing. It is not for any other Latin American processors that Visa Acceptance supports.<br><br>#### Visa Acceptance through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. Visa Acceptance through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent Visa Acceptance through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, Visa Acceptance through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### RBS WorldPay Atlanta<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Required when `processingInformation.billPaymentOptions.billPayment=true` and `pointOfSaleInformation.entryMode=keyed`.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `60` |
| `name_suffix` | `String` | Optional | Customer’s name suffix.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Second line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | City of the billing address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br>Example: 12345-6789<br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br>Example: A1B 2C3<br><br>**Constraints**: *Maximum Length*: `10` |
| `administrative_area` | `String` | Optional | State or province of the billing address. Use the State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `2` |
| `country` | `String` | Optional | Country of the billing address. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `20` |
| `email` | `String` | Optional | Customer's email address.<br><br>**Constraints**: *Maximum Length*: `256` |
| `phone_number` | `String` | Optional | Customer’s phone number.<br><br>It is recommended that you include the country code when the order is from outside the U.S.<br><br>#### Chase Paymentech Solutions<br><br>Optional field.<br><br>#### Credit Mutuel-CIC<br><br>Optional field.<br><br>#### Visa Acceptance through VisaNet<br><br>Credit card networks cannot process transactions that contain non-ASCII characters. Visa Acceptance through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent Visa Acceptance through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, Visa Acceptance through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>#### OmniPay Direct<br><br>Optional field.<br><br>#### SIX<br><br>Optional field.<br><br>#### TSYS Acquiring Solutions<br><br>Optional field.<br><br>#### Worldpay VAP<br><br>Optional field.<br><br>#### All other processors<br><br>Not used.<br><br>**Constraints**: *Maximum Length*: `15` |
| `verification_status` | `String` | Optional | Whether buyer has verified their identity. Used in case of PayPal transactions.<br><br>Possible Values:<br><br>* VERIFIED<br>* UNVERIFIED |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to11 = BillTo11.new(
  title: 'title8',
  first_name: 'firstName2',
  middle_name: 'middleName0',
  last_name: 'lastName6',
  name_suffix: 'nameSuffix8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

