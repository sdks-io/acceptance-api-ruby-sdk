
# Card 13

The expirationMonth, expirationYear and securityCode is sent to the issuer as part of network token enrollment and is not stored under the Instrument Identifier.

*This model accepts additional fields of type Object.*

## Structure

`Card13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | The customer’s payment card number, also known as the Primary Account Number (PAN). You can also use this field<br>for encoded account numbers.<br><br>**Constraints**: *Minimum Length*: `12`, *Maximum Length*: `19` |
| `expiration_month` | `String` | Optional | Two-digit month in which the payment card expires.<br><br>Format: `MM`.<br><br>Possible Values: `01` through `12`.<br><br>**Constraints**: *Maximum Length*: `2` |
| `expiration_year` | `String` | Optional | Four-digit year in which the credit card expires.<br><br>Format: `YYYY`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `security_code` | `String` | Optional | Card Verification Code.<br>This value is sent to the issuer to support the approval of a network token provision.<br>It is not persisted against the Instrument Identifier.<br><br>**Constraints**: *Maximum Length*: `4` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
card13 = Card13.new(
  number: 'number6',
  expiration_month: 'expirationMonth2',
  expiration_year: 'expirationYear2',
  security_code: 'securityCode4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

