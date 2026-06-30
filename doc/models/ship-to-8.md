
# Ship to 8

*This model accepts additional fields of type Object.*

## Structure

`ShipTo8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | `String` | Optional | shipping method for the product.<br>Possible values are:<br><br>- `sameday`<br>- `oneday`<br>- `twoday`<br>- `threeday`<br>- `lowcost`<br>- `pickup`<br>- `other`<br>- `none`<br><br>**Constraints**: *Maximum Length*: `225` |
| `first_name` | `String` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `address_2` | `String` | Optional | Second line of the shipping address<br><br>**Constraints**: *Maximum Length*: `100` |
| `locality` | `String` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | Postal code of shipping address. Consists of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `20` |
| `administrative_area` | `String` | Optional | State or province of shipping address. This is a State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `40` |
| `country` | `String` | Optional | Country of shipping address. This is a two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `phone_number` | `String` | Optional | Phone number of shipping address.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ship_to8 = ShipTo8.new(
  method: 'method0',
  first_name: 'firstName8',
  last_name: 'lastName0',
  address1: 'address16',
  address2: 'address28',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

