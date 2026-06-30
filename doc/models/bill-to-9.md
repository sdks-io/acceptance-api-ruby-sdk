
# Bill to 9

*This model accepts additional fields of type Object.*

## Structure

`BillTo9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | Customer’s first name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Customer’s last name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the billing street address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Additional address information.<br>Example: Attention - Accounts Payable<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | City of the billing address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | State of the billing address in the U.S.<br><br>**Constraints**: *Maximum Length*: `2` |
| `postal_code` | `String` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br>A 9-digit postal code must follow this format: [5 digits][dash][4 digits]<br><br>Example: 12345-6789"<br><br>**Constraints**: *Maximum Length*: `10` |
| `country` | `String` | Optional | Billing country. Use the two character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `email` | `String` | Optional | Customer’s email address, including the full<br>domain name.<br><br>**Constraints**: *Maximum Length*: `256` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to9 = BillTo9.new(
  first_name: 'firstName2',
  last_name: 'lastName6',
  address1: 'address10',
  address2: 'address24',
  locality: 'locality2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

