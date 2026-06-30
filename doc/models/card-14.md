
# Card 14

Card object used to create a network token

*This model accepts additional fields of type Object.*

## Structure

`Card14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | The customer’s payment card number, also known as the Primary Account Number (PAN).<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` |
| `expiration_month` | `String` | Optional | Two-digit month in which the payment card expires.<br><br>Format: `MM`.<br><br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `expiration_year` | `String` | Optional | Four-digit year in which the credit card expires.<br><br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `type` | `String` | Optional | The type of card (Card Network).<br>Possible Values:<br><br>- 001: visa |
| `suffix` | `String` | Optional, Read-only | The customer’s latest payment card number suffix. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
card14 = Card14.new(
  number: 'number0',
  expiration_month: 'expirationMonth8',
  expiration_year: 'expirationYear6',
  type: 'type8',
  suffix: 'suffix8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

