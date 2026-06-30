
# Bill to 15

*This model accepts additional fields of type Object.*

## Structure

`BillTo15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | Customer’s first name. This name must be the same as the name on the card.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Customer’s last name. This name must be the same as the name on the card.<br><br>**Constraints**: *Maximum Length*: `60` |
| `company` | `String` | Optional | Name of the customer’s company.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | Payment card billing street address as it appears on the credit card issuer’s records.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Additional address information.<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | Payment card billing city.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | State or province of the billing address. Use the State, Province, and Territory Codes for the United States<br>and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `postal_code` | `String` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>**Example** `12345-6789`<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>**Example** `A1B 2C3`<br><br>**Constraints**: *Maximum Length*: `10` |
| `country` | `String` | Optional | Payment card billing country. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `email` | `String` | Optional | Customer's email address, including the full domain name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `phone_number` | `String` | Optional | Customer’s phone number.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to15 = BillTo15.new(
  first_name: 'firstName8',
  last_name: 'lastName0',
  company: 'company4',
  address1: 'address14',
  address2: 'address28',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

