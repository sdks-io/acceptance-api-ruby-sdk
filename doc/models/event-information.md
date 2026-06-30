
# Event Information

*This model accepts additional fields of type Object.*

## Structure

`EventInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date` | `String` | Optional | The date of the event. |
| `type` | `String` | Optional | The type of the event. |
| `total_tickets` | `String` | Optional | The total number of tickets for the event. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
event_information = EventInformation.new(
  date: 'date6',
  type: 'type0',
  total_tickets: 'totalTickets0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

