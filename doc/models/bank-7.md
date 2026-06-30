
# Bank 7

*This model accepts additional fields of type Object.*

## Structure

`Bank7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`Account9`](../../doc/models/account-9.md) | Optional | - |
| `iban` | `String` | Optional | International Bank Account Number (IBAN).<br><br>#### SEPA<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `34` |
| `swift_code` | `String` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br><br>#### BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `20` |
| `scheme` | `String` | Optional | The scheme that sets the rules for the direct<br>debit process. Possible values:<br><br>- SEPA<br>- BACS<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `25` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank7 = Bank7.new(
  account: Account9.new(
    number: 'number8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  iban: 'iban0',
  swift_code: 'swiftCode2',
  scheme: 'scheme6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

