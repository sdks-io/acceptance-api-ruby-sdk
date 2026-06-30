
# Last Destination

*This model accepts additional fields of type Object.*

## Structure

`LastDestination`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `String` | Optional | Country of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `locality` | `String` | Optional | City of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `90` |
| `latitude` | `String` | Optional | Latitude of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `longitude` | `String` | Optional | Longitude of last destination on the route.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
last_destination = LastDestination.new(
  country: 'country4',
  locality: 'locality0',
  latitude: 'latitude6',
  longitude: 'longitude4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

