
# Travel Information 1

*This model accepts additional fields of type Object.*

## Structure

`TravelInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `duration` | `String` | Optional | Duration for which the vehicle was rented or lodge/hotel was booked.<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
travel_information1 = TravelInformation1.new(
  duration: 'duration2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

