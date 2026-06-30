
# Ship to 1

*This model accepts additional fields of type Object.*

## Structure

`ShipTo1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `firstname` | `String` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `lastname` | `String` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `address_2` | `String` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `locality` | `String` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | State or province of shipping address. This is a State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `40` |
| `postal_code` | `String` | Optional | Postal code of the shipping address. Consists of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `20` |
| `country` | `String` | Optional | Country of shipping address. This is a two-character ISO Standard Country Codes.<br><br>**Constraints**: *Maximum Length*: `2` |
| `phone_number` | `String` | Optional | Phone number of the recipient.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ship_to1 = ShipTo1.new(
  firstname: 'firstname0',
  lastname: 'lastname6',
  address1: 'address10',
  address2: 'address24',
  locality: 'locality2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

