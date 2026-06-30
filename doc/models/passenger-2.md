
# Passenger 2

*This model accepts additional fields of type Object.*

## Structure

`Passenger2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | Passenger classification associated with the price of the ticket. You can use one of the following values:<br><br>- `ADT`: Adult<br>- `CNN`: Child<br>- `INF`: Infant<br>- `YTH`: Youth<br>- `STU`: Student<br>- `SCR`: Senior Citizen<br>- `MIL`: Military<br><br>**Constraints**: *Maximum Length*: `32` |
| `status` | `String` | Optional | Your company's passenger classification, such as with a frequent flyer program. In this case, you might use<br>values such as `standard`, `gold`, or `platinum`.<br><br>**Constraints**: *Maximum Length*: `32` |
| `phone` | `String` | Optional | Passenger's phone number. If the order is from outside the U.S., Visa Acceptance recommends that you include<br>the [ISO Standard Country Codes](<br><br>**Constraints**: *Maximum Length*: `15` |
| `first_name` | `String` | Optional | Passenger's first name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Passenger's last name.<br><br>**Constraints**: *Maximum Length*: `60` |
| `id` | `String` | Optional | ID of the passenger to whom the ticket was issued. For example, you can use this field for the frequent flyer<br>number.<br><br>**Constraints**: *Maximum Length*: `40` |
| `email` | `String` | Optional | Passenger's email address, including the full domain name, such as jdoe@example.com.<br><br>**Constraints**: *Maximum Length*: `255` |
| `nationality` | `String` | Optional | Passenger's nationality country. Use the two character [ISO Standard Country Codes](<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
passenger2 = Passenger2.new(
  type: 'type2',
  status: 'status0',
  phone: 'phone2',
  first_name: 'firstName6',
  last_name: 'lastName2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

