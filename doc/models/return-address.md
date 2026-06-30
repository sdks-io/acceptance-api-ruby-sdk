
# Return Address

*This model accepts additional fields of type Object.*

## Structure

`ReturnAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `String` | Optional | City where the auto was returned to the rental agency.<br><br>**Constraints**: *Maximum Length*: `25` |
| `state` | `String` | Optional | State in which the auto was returned to the rental agency. Use the [State, Province, and Territory Codes for the United States and Canada](<br><br>For authorizations, this field is supported for Visa, MasterCard, and American Express.<br><br>For captures, this field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `3` |
| `country` | `String` | Optional | Country where the auto was returned to the rental agency. Use the [ISO Standard Country Codes](<br><br>**Constraints**: *Maximum Length*: `3` |
| `location_id` | `String` | Optional | Code, address, phone number, etc. used to identify the location of the auto rental return.<br>This field is supported only for MasterCard and American Express.<br><br>**Constraints**: *Maximum Length*: `10` |
| `address_1` | `String` | Optional | When merchant wants to send the rental address's street address.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | When merchant wants to send the return address's postal code.<br><br>**Constraints**: *Maximum Length*: `50` |
| `location` | `String` | Optional | This field contains the location where the taxi passenger was dropped off or where the auto rental vehicle was returned.<br><br>**Constraints**: *Maximum Length*: `38` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
return_address = ReturnAddress.new(
  city: 'city4',
  state: 'state8',
  country: 'country0',
  location_id: 'locationId8',
  address1: 'address16',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

