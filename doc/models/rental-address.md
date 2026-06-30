
# Rental Address

*This model accepts additional fields of type Object.*

## Structure

`RentalAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `String` | Optional | City in which the auto was rented.<br><br>For authorizations, this field is supported for Visa, MasterCard, and American Express.<br><br>For captures, this field is supported only for American Express.<br><br>For all other card types, this field is ignored.<br><br>**Constraints**: *Maximum Length*: `25` |
| `state` | `String` | Optional | State in which the auto was rented. Use the [State, Province, and Territory Codes for the United States and Canada](<br><br>**Constraints**: *Maximum Length*: `3` |
| `country` | `String` | Optional | Country where the auto was rented. Use the [ISO Standard Country Codes.](<br>This field is supported only for American Express.<br><br>**Constraints**: *Maximum Length*: `3` |
| `location_id` | `String` | Optional | The agency code, address, phone number, etc., used to identify the location where the vehicle was rented.<br><br>**Constraints**: *Maximum Length*: `10` |
| `address_1` | `String` | Optional | Address from where the vehicle was rented.<br><br>**Constraints**: *Maximum Length*: `13` |
| `address_2` | `String` | Optional | Address from where the vehicle was rented.<br><br>**Constraints**: *Maximum Length*: `13` |
| `postal_code` | `String` | Optional | When merchant wants to send the rental address's postal code.<br><br>**Constraints**: *Maximum Length*: `50` |
| `location` | `String` | Optional | This field contains the location where a taxi passenger was picked up or where an auto rental vehicle was picked up. In most cases, this is the rental agency's business name that appears on the storefront and/or customer receipts, commonly referred to as the DBA (Doing Business As) name. However, if the vehicle was picked up at another location (e.g., a hotel,auto dealership, repair shop, etc.), the name of that location should be used. This entry must be easily recognized by the Cardmember to avoid unnecessary inquiries. If the name is more than 38  characters, use proper and meaningful abbreviation, when possible.<br><br>**Constraints**: *Maximum Length*: `38` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
rental_address = RentalAddress.new(
  city: 'city4',
  state: 'state8',
  country: 'country0',
  location_id: 'locationId8',
  address1: 'address16',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

