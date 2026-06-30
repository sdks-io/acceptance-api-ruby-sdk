
# Bank Account Validation

*This model accepts additional fields of type Object.*

## Structure

`BankAccountValidation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `raw_validation_code` | `Integer` | Optional | Raw Validation Codes for routing number and account number<br><br>    Possible values:<br>    • -1: Unable to perform validation/Unknown error<br>    • -2: Service Unavailable<br>    • 12 to 16: Validation results |
| `result_code` | `Integer` | Optional | Result codes for account number and routing number<br><br>    Possible values: 00, 04, 98, 99 |
| `result_message` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_account_validation = BankAccountValidation.new(
  raw_validation_code: 12,
  result_code: 158,
  result_message: 'resultMessage4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

