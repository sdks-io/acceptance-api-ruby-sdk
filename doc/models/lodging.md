
# Lodging

*This model accepts additional fields of type Object.*

## Structure

`Lodging`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `check_in_date` | `String` | Optional | Date on which the guest checked in. In the case of a no-show or a reservation, the scheduled arrival date.<br>Format: `MMDDYY`. For best interchange rates, make sure it is a valid date.<br><br>**Constraints**: *Maximum Length*: `6` |
| `check_out_date` | `String` | Optional | Date on which the guest checked out.<br>Format: `MMDDYY`. For best interchange rates, make sure it is a valid date.<br><br>**Constraints**: *Maximum Length*: `6` |
| `room` | [`Array[Room]`](../../doc/models/room.md) | Optional | The object containing the number of nights and the daily rate that applies for that no of nights. |
| `smoking_preference` | `String` | Optional | Smoking preference of the guest.<br>Possible values:<br><br>- `Y`: smoking room<br>- `N`: non-smoking room<br><br>**Constraints**: *Maximum Length*: `1` |
| `number_of_rooms` | `Integer` | Optional | Number of rooms booked by the cardholder.<br><br>**Constraints**: `>= 1`, `<= 99` |
| `number_of_guests` | `Integer` | Optional | Number of guests staying in the room.<br><br>**Constraints**: `>= 1`, `<= 99` |
| `room_bed_type` | `String` | Optional | Type of room, such as queen, king, or two doubles.<br><br>**Constraints**: *Maximum Length*: `12` |
| `room_tax_type` | `String` | Optional | Type of tax, such as tourist or hotel.<br><br>**Constraints**: *Maximum Length*: `10` |
| `room_rate_type` | `String` | Optional | Type of rate, such as corporate or senior citizen.<br><br>**Constraints**: *Maximum Length*: `12` |
| `guest_name` | `String` | Optional | Name of the guest under which the room is reserved.<br><br>**Constraints**: *Maximum Length*: `40` |
| `customer_service_phone_number` | `String` | Optional | Your toll-free customer service phone number.<br><br>**Constraints**: *Maximum Length*: `17` |
| `corporate_client_code` | `String` | Optional | Code assigned to a business. You can use this code to identify corporate rates and discounts for guests.<br><br>**Constraints**: *Maximum Length*: `17` |
| `additional_discount_amount` | `String` | Optional | Amount of an additional coupon or discount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `room_location` | `String` | Optional | Location of room, such as lake view or ocean view.<br><br>**Constraints**: *Maximum Length*: `10` |
| `special_program_code` | `String` | Optional | Code that identifies special circumstances.<br>Possible values:<br><br>- `1`: lodging (default)<br>- `2`: no show reservation<br>- `3`: advanced deposit<br><br>**Constraints**: *Maximum Length*: `1` |
| `total_tax_amount` | `String` | Optional | Total tax amount.<br><br>**Constraints**: *Maximum Length*: `12` |
| `prepaid_cost` | `String` | Optional | Prepaid amount, such as a deposit.<br><br>**Constraints**: *Maximum Length*: `12` |
| `food_and_beverage_cost` | `String` | Optional | Cost for all food and beverages.<br><br>**Constraints**: *Maximum Length*: `12` |
| `room_tax_amount` | `String` | Optional | Total tax for the room.<br><br>**Constraints**: *Maximum Length*: `12` |
| `adjustment_amount` | `String` | Optional | Adjusted amount charged in addition to the reservation amount after the stay is complete.<br><br>**Constraints**: *Maximum Length*: `12` |
| `phone_cost` | `String` | Optional | Cost of telephone services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `restaurant_cost` | `String` | Optional | Cost of restaurant purchases<br><br>**Constraints**: *Maximum Length*: `12` |
| `room_service_cost` | `String` | Optional | Cost of room service.<br><br>**Constraints**: *Maximum Length*: `12` |
| `mini_bar_cost` | `String` | Optional | Cost of mini-bar purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `laundry_cost` | `String` | Optional | Cost of laundry services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `miscellaneous_cost` | `String` | Optional | Miscellaneous costs.<br><br>**Constraints**: *Maximum Length*: `12` |
| `gift_shop_cost` | `String` | Optional | Cost of gift shop purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `movie_cost` | `String` | Optional | Cost of movies.<br><br>**Constraints**: *Maximum Length*: `12` |
| `health_club_cost` | `String` | Optional | Cost of health club services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `valet_parking_cost` | `String` | Optional | Cost of valet parking services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `cash_disbursement_cost` | `String` | Optional | Cost of the cash that was disbursed plus any associated service fees<br><br>**Constraints**: *Maximum Length*: `12` |
| `non_room_cost` | `String` | Optional | Cost of non-room purchases, such as meals and gifts.<br><br>**Constraints**: *Maximum Length*: `12` |
| `business_center_cost` | `String` | Optional | Cost of business center services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `lounge_bar_cost` | `String` | Optional | Cost of lounge and bar purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `transportation_cost` | `String` | Optional | Cost of transportation services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `gratuity_amount` | `String` | Optional | Gratuity.<br><br>**Constraints**: *Maximum Length*: `12` |
| `conference_room_cost` | `String` | Optional | Cost of conference room services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `audio_visual_cost` | `String` | Optional | Cost of audio visual services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `banquest_cost` | `String` | Optional | Cost of banquet services.<br><br>**Constraints**: *Maximum Length*: `12` |
| `non_room_tax_amount` | `String` | Optional | Tax on non-room purchases.<br><br>**Constraints**: *Maximum Length*: `12` |
| `early_check_out_cost` | `String` | Optional | Service fee for early departure.<br><br>**Constraints**: *Maximum Length*: `12` |
| `internet_access_cost` | `String` | Optional | Cost of Internet access.<br><br>**Constraints**: *Maximum Length*: `12` |
| `name` | `String` | Optional | Name of the hotel for which the reservation is for. Mandatory in case the<br>merchant’s business type is Hotel.<br><br>**Constraints**: *Maximum Length*: `255` |
| `hotel_name` | `String` | Optional | The name of the hotel for which the reservation was made. |
| `check_in_date_time` | `String` | Optional | The date of the check-in in GMT+8 offset. |
| `check_out_date_time` | `String` | Optional | The date of the check-out in GMT+8 offset. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
lodging = Lodging.new(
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
)
```

