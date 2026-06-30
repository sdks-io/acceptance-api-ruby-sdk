
# Bank 2

*This model accepts additional fields of type Object.*

## Structure

`Bank2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`Account3`](../../doc/models/account-3.md) | Optional | - |
| `routing_number` | `String` | Optional | Bank routing number. This is also called the _transit number_.<br><br>**Constraints**: *Maximum Length*: `9` |
| `iban` | `String` | Optional | International Bank Account Number (IBAN) for the bank account. For some countries you can provide this number instead of the traditional bank account information. You can use this field only when scoring a direct debit transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `swift_code` | `String` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br>Required only for crossborder transactions. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank2 = Bank2.new(
  account: Account3.new(
    type: 'type0',
    number: 'number8',
    encoder_id: 'encoderId4',
    check_number: 'checkNumber6',
    check_image_reference_number: 'checkImageReferenceNumber2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  routing_number: 'routingNumber0',
  iban: 'iban2',
  swift_code: 'swiftCode0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

