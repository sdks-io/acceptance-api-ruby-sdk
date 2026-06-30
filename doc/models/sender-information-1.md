
# Sender Information 1

*This model accepts additional fields of type Object.*

## Structure

`SenderInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | First name of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `35` |
| `last_name` | `String` | Optional | Last name of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Optional for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 35 characters including spaces.<br>* Optional for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `35` |
| `address_1` | `String` | Optional | Street address of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 50 characters including spaces.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `50` |
| `locality` | `String` | Optional | City of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must not be all numeric.<br>* Must contain only ASCII characters in range 32-122.<br>* Must not be greater than 25 characters including spaces.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `25` |
| `country_code` | `String` | Optional | Country of the sender of the funds. For Gaming Payment of Winnings transactions these are the merchant details.<br><br>* Required for Mastercard Payment of Winnings (POW) transactions.<br>* Must be a valid three character ISO country code as defined by ISO 3166.<br>* Must not be greater than 3 characters.<br>* Required for POW on Barclays.<br><br>**Constraints**: *Maximum Length*: `3` |
| `account` | [`Account6`](../../doc/models/account-6.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
sender_information1 = SenderInformation1.new(
  first_name: 'firstName6',
  last_name: 'lastName2',
  address1: 'address16',
  locality: 'locality8',
  country_code: 'countryCode4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

