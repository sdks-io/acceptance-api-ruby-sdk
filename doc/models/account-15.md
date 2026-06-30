
# Account 15

*This model accepts additional fields of type Object.*

## Structure

`Account15`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `suffix` | `String` | Optional | Last four digits of the customer’s payment account number. |
| `prefix` | `String` | Optional | Bank Identification Number (BIN). This is the initial four to six numbers on a credit card account number. |
| `check_number` | `String` | Optional | Check number.<br><br>Chase Paymentech Solutions - Optional.<br>Visa Acceptance ACH Service - Not used.<br>RBS WorldPay Atlanta - Optional on debits. Required on credits.<br>TeleCheck - Strongly recommended on debit requests. Optional on credits.<br><br>**Constraints**: *Maximum Length*: `8` |
| `type` | `String` | Optional | Account type.<br><br>Possible values:<br><br>- **C**: Checking.<br>- **G**: General ledger. This value is supported only on Wells Fargo ACH.<br>- **S**: Savings (U.S. dollars only).<br>- **X**: Corporate checking (U.S. dollars only).<br><br>**Constraints**: *Maximum Length*: `1` |
| `name` | `String` | Optional | Name used on the bank account. You can use this field only when scoring a direct debit transaction |
| `check_digit` | `String` | Optional | Code used to validate the customer’s account number.<br>Required for some countries if you do not or are not<br>allowed to provide the IBAN instead. You may use this<br>field only when scoring a direct debit transaction. |
| `encoder_id` | `String` | Optional | Identifier for the bank that provided the customer’s encoded account number.<br><br>To obtain the bank identifier, contact your processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account15 = Account15.new(
  suffix: 'suffix8',
  prefix: 'prefix6',
  check_number: 'checkNumber4',
  type: 'type8',
  name: 'name8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

