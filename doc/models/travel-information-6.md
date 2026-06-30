
# Travel Information 6

*This model accepts additional fields of type Object.*

## Structure

`TravelInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `auto_rental` | [`AutoRental5`](../../doc/models/auto-rental-5.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
travel_information6 = TravelInformation6.new(
  auto_rental: AutoRental5.new(
    company_name: 'companyName2',
    affiliate_name: 'affiliateName4',
    rental_address: RentalAddress.new(
      city: 'city6',
      state: 'state0',
      country: 'country8',
      location_id: 'locationId6',
      address1: 'address12',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    return_address: ReturnAddress.new(
      city: 'city0',
      state: 'state4',
      country: 'country4',
      location_id: 'locationId2',
      address1: 'address12',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    return_date_time: 'returnDateTime2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

