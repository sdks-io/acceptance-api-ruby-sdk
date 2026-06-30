
# Travel

*This model accepts additional fields of type Object.*

## Structure

`Travel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `actual_final_destination` | [`ActualFinalDestination`](../../doc/models/actual-final-destination.md) | Optional | - |
| `first_departure` | [`FirstDeparture`](../../doc/models/first-departure.md) | Optional | - |
| `first_destination` | [`FirstDestination`](../../doc/models/first-destination.md) | Optional | - |
| `last_destination` | [`LastDestination`](../../doc/models/last-destination.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
travel = Travel.new(
  actual_final_destination: ActualFinalDestination.new(
    country: 'country6',
    locality: 'locality2',
    latitude: 'latitude4',
    longitude: 'longitude6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  first_departure: FirstDeparture.new(
    country: 'country2',
    locality: 'locality8',
    latitude: 'latitude2',
    longitude: 'longitude2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  first_destination: FirstDestination.new(
    country: 'country6',
    locality: 'locality2',
    latitude: 'latitude4',
    longitude: 'longitude6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  last_destination: LastDestination.new(
    country: 'country4',
    locality: 'locality0',
    latitude: 'latitude4',
    longitude: 'longitude4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

