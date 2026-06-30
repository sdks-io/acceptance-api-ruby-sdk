
# Service Location

*This model accepts additional fields of type Object.*

## Structure

`ServiceLocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `locality` | `String` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location city name. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `20` |
| `country_subdivision_code` | `String` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location country subdivision code. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `9` |
| `country_code` | `String` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location country code. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `3` |
| `postal_code` | `String` | Optional | #### Visa Platform Connect<br><br>Merchant’s service location postal code. When merchant provides services from a location other than the location identified as merchant location.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
service_location = ServiceLocation.new(
  locality: 'locality6',
  country_subdivision_code: 'countrySubdivisionCode8',
  country_code: 'countryCode8',
  postal_code: 'postalCode2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

