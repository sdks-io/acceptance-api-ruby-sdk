
# Auto Rental 5

*This model accepts additional fields of type Object.*

## Structure

`AutoRental5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `company_name` | `String` | Optional | Merchant to send their auto rental company name<br><br>**Constraints**: *Maximum Length*: `50` |
| `affiliate_name` | `String` | Optional | When merchant wants to send the affiliate name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `rental_address` | [`RentalAddress`](../../doc/models/rental-address.md) | Optional | - |
| `return_address` | [`ReturnAddress`](../../doc/models/return-address.md) | Optional | - |
| `return_date_time` | `String` | Optional | Date/time the auto was returned to the rental agency.<br>Format: `yyyy-MM-dd HH-mm-ss z`<br>This field is supported for Visa, MasterCard, and American Express.<br><br>**Constraints**: *Maximum Length*: `21` |
| `rental_date_time` | `String` | Optional | Date/time the auto was picked up from the rental agency.<br>Format: `yyyy-MM-dd HH-mm-ss z`<br>This field is supported for Visa, MasterCard, and American Express.<br><br>**Constraints**: *Maximum Length*: `21` |
| `customer_name` | `String` | Optional | Name of the individual making the rental agreement.<br><br>Valid data lengths by card:<br><br>\|Card Specific Validation\|VISA\|MasterCard\|Discover\|AMEX\|<br>\|--- \|--- \|--- \|--- \|<br>\| Filed Length\| 40\| 40\| 29\| 26\|<br>\| Field Type\| AN\| ANS\| AN\| AN\|<br>\| M/O/C\| O\| M\| M\| M\|<br><br>**Constraints**: *Maximum Length*: `40` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
auto_rental5 = AutoRental5.new(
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
)
```

