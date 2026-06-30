
# Bank 11

*This model accepts additional fields of type Object.*

## Structure

`Bank11`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `swift_code` | `String` | Optional | Bank’s SWIFT code. You can use this field only when scoring a direct debit transaction.<br>Required only for crossborder transactions. |
| `account` | [`Account12`](../../doc/models/account-12.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank11 = Bank11.new(
  swift_code: 'swiftCode4',
  account: Account12.new(
    number: 'number8',
    iban: 'iban4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

