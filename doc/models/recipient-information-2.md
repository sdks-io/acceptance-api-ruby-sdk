
# Recipient Information 2

*This model accepts additional fields of type Object.*

## Structure

`RecipientInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | The account ID of the recipient. |
| `create_date` | `String` | Optional | The date when the recipient's account was created. |
| `email` | `String` | Optional | The email address of the recipient |
| `country_code` | `String` | Optional | The country code of the recipient. |
| `business_name` | `String` | Optional | The business name of the recipient. |
| `risk_popularity_score` | `String` | Optional | The risk popularity score of the recipient. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recipient_information2 = RecipientInformation2.new(
  account_id: 'accountId8',
  create_date: 'createDate4',
  email: 'email8',
  country_code: 'countryCode6',
  business_name: 'businessName6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

