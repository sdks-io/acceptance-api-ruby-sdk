
# Travel Information

*This model accepts additional fields of type Object.*

## Structure

`TravelInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `duration` | `String` | Optional | Duration of the auto rental or lodging rental.<br><br>#### Auto rental<br><br>This field is supported for Visa, MasterCard, and American Express.<br>**Important** If this field is not included when the `processingInformation.industryDataType` is auto rental,<br>the transaction is declined.<br><br>**Constraints**: *Maximum Length*: `2` |
| `agency` | [`Agency`](../../doc/models/agency.md) | Optional | - |
| `auto_rental` | [`AutoRental`](../../doc/models/auto-rental.md) | Optional | - |
| `lodging` | [`Lodging`](../../doc/models/lodging.md) | Optional | - |
| `transit` | [`Transit`](../../doc/models/transit.md) | Optional | - |
| `vehicle_data` | [`VehicleData`](../../doc/models/vehicle-data.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
travel_information = TravelInformation.new(
  duration: 'duration0',
  agency: Agency.new(
    code: 'code4',
    name: 'name6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  auto_rental: AutoRental.new(
    no_show_indicator: false,
    customer_name: 'customerName0',
    vehicle_class: 'vehicleClass4',
    distance_travelled: 'distanceTravelled6',
    distance_unit: 'distanceUnit0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  lodging: Lodging.new(
    check_in_date: 'checkInDate0',
    check_out_date: 'checkOutDate2',
    room: [
      Room.new(
        daily_rate: 'dailyRate0',
        number_of_nights: 138,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      Room.new(
        daily_rate: 'dailyRate0',
        number_of_nights: 138,
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    smoking_preference: 'smokingPreference2',
    number_of_rooms: 16,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  transit: Transit.new(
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

