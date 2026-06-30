
# First Departure

*This model accepts additional fields of type Object.*

## Structure

`FirstDeparture`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `String` | Optional | Country of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `locality` | `String` | Optional | City of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `latitude` | `String` | Optional | Latitude of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `longitude` | `String` | Optional | Longitude of first departure on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
first_departure = FirstDeparture.new(
  country: 'country2',
  locality: 'locality2',
  latitude: 'latitude8',
  longitude: 'longitude2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

