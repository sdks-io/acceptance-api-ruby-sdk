
# Ship to 26

*This model accepts additional fields of type Object.*

## Structure

`ShipTo26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `address_1` | `String` | Optional | First line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Second line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_3` | `String` | Optional | Third line of the shipping address. |
| `address_4` | `String` | Optional | Fourth line of the shipping address.<br><br>**Constraints**: *Maximum Length*: `60` |
| `administrative_area` | `String` | Optional | State or province of the shipping address.<br><br>Use the [State, Province, and Territory Codes for the United States and Canada](<br><br>**Constraints**: *Maximum Length*: `2` |
| `building_number` | `String` | Optional | Building number in the street address.<br><br>**Constraints**: *Maximum Length*: `15` |
| `country` | `String` | Optional | Country of the shipping address.<br><br>Use the two-character [ISO Standard Country Codes.]( |
| `district` | `String` | Optional | Neighborhood, community, or region within a city or municipality.<br><br>**Constraints**: *Maximum Length*: `50` |
| `locality` | `String` | Optional | City of the shipping address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>**Constraints**: *Maximum Length*: `10` |
| `first_name` | `String` | Optional | First name of the recipient<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Last name of the recipient.<br><br>**Constraints**: *Maximum Length*: `60` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ship_to26 = ShipTo26.new(
  address1: 'Visa Acceptance',
  address2: 'Victoria House',
  address3: '15-17 Gloucester Street',
  address4: 'string',
  administrative_area: 'CA',
  building_number: 'string',
  country: 'GB',
  district: 'string',
  locality: 'Belfast',
  postal_code: 'BT1 4LS',
  first_name: 'John',
  last_name: 'Doe',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

