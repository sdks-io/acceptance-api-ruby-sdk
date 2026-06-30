
# Ship to 7

*This model accepts additional fields of type Object.*

## Structure

`ShipTo7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | First name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `address_2` | `String` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `100` |
| `locality` | `String` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `40` |
| `administrative_area` | `String` | Optional | State or province of the shipping address. Use the [State, Province, and Territory Codes for the United States and Canada]( (maximum length: 2)<br><br>**Constraints**: *Maximum Length*: `40` |
| `postal_code` | `String` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `20` |
| `country` | `String` | Optional | Country of the shipping address. Use the two-character [ISO Standard Country Codes.](<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ship_to7 = ShipTo7.new(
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

