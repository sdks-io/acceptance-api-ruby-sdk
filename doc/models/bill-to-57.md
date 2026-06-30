
# Bill to 57

*This model accepts additional fields of type Object.*

## Structure

`BillTo57`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_1` | `String` | Optional | Payment card billing street address as it appears on the credit card issuer’s records.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Used for additional address information. For example: _Attention: Accounts Payable_<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_3` | `String` | Optional | Additional address information (third line of the billing address)<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_4` | `String` | Optional | Additional address information (fourth line of the billing address)<br><br>**Constraints**: *Maximum Length*: `60` |
| `administrative_area` | `String` | Optional | State or province of the billing address. Use the [State, Province, and Territory Codes for the United States and Canada](<br><br>**Constraints**: *Maximum Length*: `20` |
| `building_number` | `String` | Optional | Building number in the street address.<br><br>**Constraints**: *Maximum Length*: `256` |
| `country` | `String` | Optional | Payment card billing country. Use the two-character [ISO Standard Country Codes](<br><br>**Constraints**: *Maximum Length*: `2` |
| `district` | `String` | Optional | Customer’s neighborhood, community, or region (a barrio in Brazil) within the city or municipality<br><br>**Constraints**: *Maximum Length*: `50` |
| `locality` | `String` | Optional | Payment card billing city.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `10` |
| `company` | [`Company5`](../../doc/models/company-5.md) | Optional | - |
| `email` | `String` | Optional | Customer's email address, including the full domain name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `first_name` | `String` | Optional | Customer’s first name. This name must be the same as the name on the card<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Customer’s last name. This name must be the same as the name on the card.<br><br>**Constraints**: *Maximum Length*: `60` |
| `middle_name` | `String` | Optional | Customer’s middle name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `name_suffix` | `String` | Optional | Customer’s name suffix.<br><br>**Constraints**: *Maximum Length*: `60` |
| `title` | `String` | Optional | Title.<br><br>**Constraints**: *Maximum Length*: `60` |
| `phone_number` | `String` | Optional | Customer’s phone number. |
| `phone_type` | `String` | Optional | Customer's phone number type.<br><br>#### For Payouts:<br><br>This field may be sent only for FDC Compass.<br><br>Possible Values:<br><br>* day<br>* home<br>* night<br>* work |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to57 = BillTo57.new(
  address1: '277 Park Avenue',
  address2: '50th Floor',
  address3: 'Desk NY-50110',
  address4: 'address4',
  administrative_area: 'NY',
  building_number: 'buildingNumber',
  country: 'US',
  district: 'district',
  locality: 'New York',
  postal_code: '10172',
  email: 'john.doe@visa.com',
  first_name: 'John',
  last_name: 'Doe',
  middle_name: 'F',
  name_suffix: 'Jr',
  title: 'Mr',
  phone_number: '1234567890',
  phone_type: 'phoneType',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

