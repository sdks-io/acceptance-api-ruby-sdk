
# Recipient Information 1

*This model accepts additional fields of type Object.*

## Structure

`RecipientInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | First name of recipient of the funds.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Required for POW on Barclays<br><br>**Constraints**: *Maximum Length*: `35` |
| `last_name` | `String` | Optional | Last name of recipient of the funds.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Required for POW on Barclays<br><br>**Constraints**: *Maximum Length*: `35` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recipient_information1 = RecipientInformation1.new(
  first_name: 'firstName6',
  last_name: 'lastName2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

