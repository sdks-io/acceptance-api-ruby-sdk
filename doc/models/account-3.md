
# Account 3

*This model accepts additional fields of type Object.*

## Structure

`Account3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | Account type.<br><br>Possible values:<br><br>- **C**: Checking.<br>- **G**: General ledger. This value is supported only on Wells Fargo ACH.<br>- **S**: Savings (U.S. dollars only).<br>- **X**: Corporate checking (U.S. dollars only).<br><br>**Constraints**: *Maximum Length*: `1` |
| `number` | `String` | Optional | Account number.<br><br>When processing encoded account numbers, use this field for the encoded account number.<br><br>**Constraints**: *Maximum Length*: `17` |
| `encoder_id` | `String` | Optional | Identifier for the bank that provided the customer’s encoded account number.<br><br>To obtain the bank identifier, contact your processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `check_number` | `String` | Optional | Check number.<br><br>Chase Paymentech Solutions - Optional.<br>Visa Acceptance ACH Service - Not used.<br>RBS WorldPay Atlanta - Optional on debits. Required on credits.<br>TeleCheck - Strongly recommended on debit requests. Optional on credits.<br><br>**Constraints**: *Maximum Length*: `8` |
| `check_image_reference_number` | `String` | Optional | Image reference number associated with the check. You cannot include any special characters.<br><br>**Constraints**: *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account3 = Account3.new(
  type: 'type0',
  number: 'number2',
  encoder_id: 'encoderId6',
  check_number: 'checkNumber6',
  check_image_reference_number: 'checkImageReferenceNumber2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

