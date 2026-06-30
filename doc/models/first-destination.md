
# First Destination

*This model accepts additional fields of type Object.*

## Structure

`FirstDestination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `String` | Optional | Country of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `locality` | `String` | Optional | City of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `latitude` | `String` | Optional | Latitude of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `longitude` | `String` | Optional | Longitude of first destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
first_destination = FirstDestination.new(
  country: 'country2',
  locality: 'locality8',
  latitude: 'latitude2',
  longitude: 'longitude2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

