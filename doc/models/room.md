
# Room

*This model accepts additional fields of type Object.*

## Structure

`Room`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `daily_rate` | `String` | Optional | Daily cost of the room.<br><br>**Constraints**: *Maximum Length*: `8` |
| `number_of_nights` | `Integer` | Optional | Number of nights billed at the rate specified by `travelInformation.lodging.room[].dailyRate`.<br><br>**Constraints**: `>= 1`, `<= 9999` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
room = Room.new(
  daily_rate: 'dailyRate0',
  number_of_nights: 138,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

