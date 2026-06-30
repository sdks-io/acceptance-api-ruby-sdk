
# Bill to 16

This information is sent to the issuer as part of network token enrollment and is not stored under the Instrument Identifier.

*This model accepts additional fields of type Object.*

## Structure

`BillTo16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_1` | `String` | Optional | Payment card billing street address as it appears on the credit card issuer’s records.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Additional address information.<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | Payment card billing city.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | State or province of the billing address. Use the State, Province, and Territory Codes for the United States<br>and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `postal_code` | `String` | Optional | Postal code for the billing address. The postal code must consist of 5 to 9 digits.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>**Example** `12345-6789`<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>**Example** `A1B 2C3`<br><br>**Constraints**: *Maximum Length*: `10` |
| `country` | `String` | Optional | Payment card billing country. Use the two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to16 = BillTo16.new(
  address1: 'address18',
  address2: 'address22',
  locality: 'locality0',
  administrative_area: 'administrativeArea6',
  postal_code: 'postalCode8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

