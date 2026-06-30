
# Bank 13

*This model accepts additional fields of type Object.*

## Structure

`Bank13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `routing_number` | `String` | Optional | Bank routing number. This is also called the transit number. |
| `branch_code` | `String` | Optional | Code used to identify the branch of the customer’s bank.<br>Required for some countries if you do not or are not<br>allowed to provide the IBAN. Use this field only when<br>scoring a direct debit transaction. |
| `swift_code` | `String` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br>Required only for crossborder transactions. |
| `bank_code` | `String` | Optional | Country-specific code used to identify the customer’s<br>bank. Required for some countries if you do not or are not<br>allowed to provide the IBAN instead. You can use this field<br>only when scoring a direct debit transaction. |
| `iban` | `String` | Optional | International Bank Account Number (IBAN) for the bank account. For some countries you can provide this number instead of the traditional bank account information. You can use this field only when scoring a direct debit transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `account` | [`Account15`](../../doc/models/account-15.md) | Optional | - |
| `mandate` | [`Mandate1`](../../doc/models/mandate-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank13 = Bank13.new(
  routing_number: 'routingNumber8',
  branch_code: 'branchCode2',
  swift_code: 'swiftCode2',
  bank_code: 'bankCode6',
  iban: 'iban0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

