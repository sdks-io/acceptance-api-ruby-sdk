
# Travel Information 8

*This model accepts additional fields of type Object.*

## Structure

`TravelInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agency` | [`Agency5`](../../doc/models/agency-5.md) | Optional | - |
| `journey_type` | `String` | Optional | The type of journey. |
| `actual_final_destination` | `String` | Optional | The actual final destination of the travel. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
travel_information8 = TravelInformation8.new(
  agency: Agency5.new(
    start_date: 'startDate4',
    end_date: 'endDate8',
    change_of_guest: 'changeOfGuest6',
    country_code: 'countryCode8',
    locality: 'locality6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  journey_type: 'journeyType6',
  actual_final_destination: 'actualFinalDestination4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

