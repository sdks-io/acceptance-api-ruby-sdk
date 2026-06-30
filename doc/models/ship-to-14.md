
# Ship to 14

*This model accepts additional fields of type Object.*

## Structure

`ShipTo14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `company` | `String` | Optional | Company associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | State or province of the shipping address. Use 2 character the State,<br>Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `postal_code` | `String` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>Example A1B 2C3<br><br>**American Express Direct**\<br>Before sending the postal code to the processor, all nonalphanumeric characters are removed and, if the<br>remaining value is longer than nine characters, truncates the value starting from the right side.<br><br>**Constraints**: *Maximum Length*: `10` |
| `country` | `String` | Optional | Country of the shipping address. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `email` | `String` | Optional | Email associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `320` |
| `phone_number` | `String` | Optional | Phone number associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ship_to14 = ShipTo14.new(
  first_name: 'firstName0',
  last_name: 'lastName8',
  company: 'company4',
  address1: 'address12',
  address2: 'address26',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

