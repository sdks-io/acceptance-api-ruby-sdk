
# Transit

*This model accepts additional fields of type Object.*

## Structure

`Transit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `airline` | [`Airline`](../../doc/models/airline.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transit = Transit.new(
  airline: Airline.new(
    is_domestic: 'isDomestic8',
    booking_reference_number: 'bookingReferenceNumber6',
    carrier_name: 'carrierName0',
    ticket_issuer: TicketIssuer.new(
      code: 'code2',
      name: 'name4',
      address: 'address0',
      locality: 'locality6',
      administrative_area: 'administrativeArea0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ticket_number: 'ticketNumber4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

