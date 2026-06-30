
# Auto Rental

*This model accepts additional fields of type Object.*

## Structure

`AutoRental`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `no_show_indicator` | `TrueClass \| FalseClass` | Optional | No Show Indicator provides an indicator noting that the individual did not show up after making a reservation for a vehicle.<br>Possible values:<br><br>- true<br>- false |
| `customer_name` | `String` | Optional | Name of the individual making the rental agreement.<br><br>Valid data lengths by card:<br><br>\|Card Specific Validation\|VISA\|MasterCard\|Discover\|AMEX\|<br>\|--- \|--- \|--- \|--- \|<br>\| Filed Length\| 40\| 40\| 29\| 26\|<br>\| Field Type\| AN\| ANS\| AN\| AN\|<br>\| M/O/C\| O\| M\| M\| M\|<br><br>**Constraints**: *Maximum Length*: `40` |
| `vehicle_class` | `String` | Optional | Classification of the rented auto.<br><br>**NOTE** For VISA, this is a 2-byte optional code.<br><br>Valid values for American Express & MasterCard:<br><br>\|American Express \|MasterCard \|Description\|<br>\|--- \|--- \|--- \|<br>\| 0001\| 0001\| Mini\|<br>\| 0002\| 0002\| Subcompact\|<br>\| 0003\| 0003\| Economy\|<br>\| 0004\| 0004\| Compact\|<br>\| 0005\| 0005\| Midsize\|<br>\| 0006\| 0006\| Intermediate\|<br>\| 0007\| 0007\| Standard\|<br>\| 0008\| 0008\| Fulll size\|<br>\| 0009\| 0009\| Luxury\|<br>\| 0010\| 0010\| Premium\|<br>\| 0011\| 0011\| Minivan\|<br>\| 0012\| 0012\| 12-passenger van\|<br>\| 0013\| 0013\| Moving van\|<br>\| 0014\| 0014\| 15-passenger van\|<br>\| 0015\| 0015\| Cargo van\|<br>\| 0016\| 0016\| 12-foot truck\|<br>\| 0017\| 0017\| 20-foot truck\|<br>\| 0018\| 0018\| 24-foot truck\|<br>\| 0019\| 0019\| 26-foot truck\|<br>\| 0020\| 0020\| Moped\|<br>\| 0021\| 0021\| Stretch\|<br>\| 0022\| 0022\| Regular\|<br>\| 0023\| 0023\| Unique\|<br>\| 0024\| 0024\| Exotic\|<br>\| 0025\| 0025\| Small/medium truck\|<br>\| 0026\| 0026\| Large truck\|<br>\| 0027\| 0027\| Small SUV\|<br>\| 0028\| 0028\| Medium SUV\|<br>\| 0029\| 0029\| Large SUV\|<br>\| 0030\| 0030\| Exotic SUV\|<br>\| 9999\| 9999\| Miscellaneous\|<br><br>Additional Values allowed **only** for `American Express`:<br><br>\|American Express\|MasterCard\|Description\|<br>\|--- \|--- \|--- \|<br>\| 0031\| NA\| Four Wheel Drive\|<br>\| 0032\| NA\| Special\|<br>\| 0099\| NA\| Taxi\|<br><br>**Constraints**: *Maximum Length*: `4` |
| `distance_travelled` | `String` | Optional | Total number of miles driven by the customer.<br>This field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `5` |
| `distance_unit` | `String` | Optional | Miles/Kilometers Indicator shows whether the “miles” fields are expressed in miles or kilometers.<br><br>Allowed values:<br><br>- `K` - Kilometers<br>- `M` - Miles<br><br>**Constraints**: *Maximum Length*: `1` |
| `return_date_time` | `String` | Optional | Date/time the auto was returned to the rental agency.<br>Format: `yyyy-MM-dd HH-mm-ss z`<br>This field is supported for Visa, MasterCard, and American Express.<br><br>**Constraints**: *Maximum Length*: `21` |
| `rental_date_time` | `String` | Optional | Date/time the auto was picked up from the rental agency.<br>Format: `yyyy-MM-dd HH-mm-ss z`<br>This field is supported for Visa, MasterCard, and American Express.<br><br>**Constraints**: *Maximum Length*: `21` |
| `max_free_distance` | `String` | Optional | Maximum number of free miles or kilometers allowed to a customer for the duration of the auto rental agreement.<br>This field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `4` |
| `insurance_indicator` | `TrueClass \| FalseClass` | Optional | Used for MC and Discover<br><br>Valid values:<br><br>- `true` - Yes (insurance was purchased)<br>- `false` - No (insurance was not purchased) |
| `program_code` | `String` | Optional | Used to identify special circumstances applicable to the Card Transaction or Cardholder, such as "renter” or ”show”.<br><br>This code is `2 digit` value agreed by Merchant and processor.<br><br>**Constraints**: *Maximum Length*: `2` |
| `return_address` | [`ReturnAddress`](../../doc/models/return-address.md) | Optional | - |
| `rental_address` | [`RentalAddress`](../../doc/models/rental-address.md) | Optional | - |
| `agreement_number` | `String` | Optional | Auto rental agency’s agreement (invoice) number provided to the customer. It is used to trace any inquiries about transactions.<br>This field is supported for Visa, MasterCard, and American Express.<br>This Merchant-defined value, which may be composed of any combination of characters and/or numerals, may become<br>part of the descriptive bill on the Cardmember's statement.<br><br>**Constraints**: *Maximum Length*: `25` |
| `odometer_reading` | `String` | Optional | Odometer reading at time of vehicle rental.<br><br>**Constraints**: *Maximum Length*: `8` |
| `vehicle_identification_number` | `String` | Optional | This field contains a unique identifier assigned by the company to the vehicle.<br><br>**Constraints**: *Maximum Length*: `20` |
| `company_id` | `String` | Optional | Corporate Identifier provides the unique identifier of the corporation or entity renting the vehicle:<br><br>\|Card Specific Validation\|VISA\|MasterCard\|Discover\|AMEX\|<br>\|--- \|--- \|--- \|--- \|<br>\| Filed Length\| NA\| 12\| NA\| NA\|<br>\| Field Type\| NA\| AN\| NA\| NA\|<br>\| M/O/C\| NA\| O\| NA\| NA\|<br><br>**Constraints**: *Maximum Length*: `12` |
| `number_of_additional_drivers` | `String` | Optional | The number of additional drivers included on the rental agreement not including the individual who signed the rental agreement.<br><br>**Constraints**: *Maximum Length*: `1` |
| `driver_age` | `String` | Optional | Age of the driver renting the vehicle.<br><br>**Constraints**: *Maximum Length*: `3` |
| `special_program_code` | `String` | Optional | Program code used to identify special circumstances, such as “frequent renter” or “no show” status for the renter.<br>Possible values:<br><br>- `0`: not applicable (default)<br>- `1`: frequent renter<br>- `2`: no show<br><br>For authorizations, this field is supported only for Visa.<br><br>For captures, this field is supported for Visa, MasterCard, and American Express.<br><br>Code for special programs applicable to the Card Transaction or the Cardholder.<br><br>**Constraints**: *Maximum Length*: `2` |
| `vehicle_make` | `String` | Optional | Make of the vehicle being rented (e.g., Chevrolet or Ford).<br><br>**Constraints**: *Maximum Length*: `10` |
| `vehicle_model` | `String` | Optional | Model of the vehicle being rented (e.g., Cavalier or Focus).<br><br>**Constraints**: *Maximum Length*: `10` |
| `time_period` | `String` | Optional | Indicates the time period for which the vehicle rental rate applies (e.g., daily, weekly or monthly). Daily, Weekly and Monthly are valid values.<br><br>**Constraints**: *Maximum Length*: `7` |
| `commodity_code` | `String` | Optional | Commodity code or International description code used to classify the item. Contact your acquirer for a list of<br>codes.<br><br>**Constraints**: *Maximum Length*: `15` |
| `customer_service_phone_number` | `String` | Optional | Customer service telephone number that is used to resolve questions or disputes. Include the area code, exchange, and number.<br>This field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `17` |
| `tax_details` | [`TaxDetails`](../../doc/models/tax-details.md) | Optional | - |
| `insurance_amount` | `String` | Optional | Insurance charges.<br>Field is conditional and can include decimal point.<br><br>**Constraints**: *Maximum Length*: `12` |
| `one_way_drop_off_amount` | `String` | Optional | Extra charges incurred for a one-way rental agreement for the auto.<br>This field is supported only for Visa.<br><br>**Constraints**: *Maximum Length*: `12` |
| `adjusted_amount_indicator` | `String` | Optional | For **MasterCard** and **Discover**:<br>Adjusted amount indicator code that indicates<br>any miscellaneous charges incurred after the<br>auto was returned. Possible values:<br><br>- `A` - Drop-off charges<br>- `B` - Delivery charges<br>- `C` - Parking expenses<br>- `D` - Extra hours<br>- `E` - Violations<br>- `X` - More than one of the above charges<br><br>For **American Express**:<br>Audit indicator code that indicates any<br>adjustment for mileage, fuel, auto damage,<br>etc. made to a rental agreement and whether<br>the cardholder was notified.<br><br>Possible value for the authorization service:<br><br>- `A` (default): adjustment amount greater than 0 (zero)<br><br>Possible values for the capture service:<br><br>- `X` - Multiple adjustments<br>- `Y` - One adjustment only; Cardmember notified<br>- `Z` - One adjustment only; Cardmember not notified. This value is used as the default if the request does not include this field and includes an adjustment amount greater than 0 (zero).<br>  This is an optional field.<br><br>**Constraints**: *Maximum Length*: `1` |
| `adjusted_amount` | `String` | Optional | Adjusted Amount indicates whether any miscellaneous charges were incurred after the vehicle was returned.<br><br>For authorizations, this field is supported only for American Express.<br><br>For captures, this field is supported only for MasterCard and American Express.<br>**NOTE** For American Express, this field is required if the `travelInformation.autoRental.adjustedAmountIndicator` field<br>is included in the request and has a value; otherwise, this field is optional.<br><br>For all other card types, this field is ignored.<br><br>**Constraints**: *Maximum Length*: `12` |
| `fuel_charges` | `String` | Optional | Extra gasoline charges that extend beyond the basic rental agreement.<br>This field is supported only for Visa.<br><br>**Constraints**: *Maximum Length*: `12` |
| `weekly_rental_rate` | `String` | Optional | Weekly Rental Amount provides the amount charged for a seven-day rental period. Field - Time Period needs to be populated with Weekly if this field is present<br><br>**Constraints**: *Maximum Length*: `12` |
| `daily_rental_rate` | `String` | Optional | Daily auto rental rate charged.<br>This field is supported only for MasterCard and American Express.<br><br>Field - Time Period needs to be populated with Daily if this field is present<br><br>**Constraints**: *Maximum Length*: `12` |
| `rate_per_mile` | `String` | Optional | Rate charged for each mile.<br>This field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `12` |
| `mileage_charge` | `String` | Optional | Regular Mileage Charge provides the amount charged for regular miles traveled during vehicle rental. Two decimal places<br><br>**Constraints**: *Maximum Length*: `12` |
| `extra_mileage_charge` | `String` | Optional | Extra mileage charges that extend beyond the basic rental agreement.<br>This field is supported only for Visa.<br><br>**Constraints**: *Maximum Length*: `12` |
| `late_fee_amount` | `String` | Optional | Extra charges related to a late return of the rented auto.<br>This field is supported only for Visa.<br><br>**Constraints**: *Maximum Length*: `12` |
| `towing_charge` | `String` | Optional | (Towing Charges) provides the amount charged to tow the rental vehicle.<br><br>**Constraints**: *Maximum Length*: `4` |
| `extra_charge` | `String` | Optional | (Extra Charges) provides the extra charges associated with the vehicle rental.<br><br>**Constraints**: *Maximum Length*: `12` |
| `gps_charge` | `String` | Optional | Amount charged for renting a Global Positioning Service (GPS).<br><br>**Constraints**: *Maximum Length*: `12` |
| `phone_charge` | `String` | Optional | Additional charges incurred for phone usage included on the total bill.<br><br>**Constraints**: *Maximum Length*: `12` |
| `parking_violation_charge` | `String` | Optional | Extra charges incurred due to a parking violation for the auto.<br>This field is supported only for Visa.<br><br>**Constraints**: *Maximum Length*: `12` |
| `other_charges` | `String` | Optional | Total amount charged for all other miscellaneous charges not previously defined.<br><br>**Constraints**: *Maximum Length*: `12` |
| `company_name` | `String` | Optional | Merchant to send their auto rental company name<br><br>**Constraints**: *Maximum Length*: `50` |
| `affiliate_name` | `String` | Optional | When merchant wants to send the affiliate name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
auto_rental = AutoRental.new(
  no_show_indicator: false,
  customer_name: 'customerName2',
  vehicle_class: 'vehicleClass6',
  distance_travelled: 'distanceTravelled8',
  distance_unit: 'distanceUnit2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

