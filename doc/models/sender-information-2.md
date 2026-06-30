
# Sender Information 2

*This model accepts additional fields of type Object.*

## Structure

`SenderInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`Account14`](../../doc/models/account-14.md) | Optional | - |
| `first_name` | `String` | Optional | The first name of the sender. |
| `last_name` | `String` | Optional | The last name of the sender. |
| `email` | `String` | Optional | The email address of the sender. |
| `phone_number` | `String` | Optional | The phone number of the sender. |
| `country_code` | `String` | Optional | The country code of the sender. |
| `create_date` | `String` | Optional | The date when the sender's account was created. |
| `postal_code` | `String` | Optional | The postal code of the sender. |
| `risk_popularity_score` | `String` | Optional | The risk popularity score of the sender. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
sender_information2 = SenderInformation2.new(
  account: Account14.new(
    number: 'number8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  first_name: 'firstName2',
  last_name: 'lastName6',
  email: 'email4',
  phone_number: 'phoneNumber8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

