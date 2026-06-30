
# Bank Account

*This model accepts additional fields of type Object.*

## Structure

`BankAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | Account type.<br><br>Possible Values:<br><br>- checking : C<br>- general ledger : G This value is supported only on Wells Fargo ACH<br>- savings : S (U.S. dollars only)<br>- corporate checking : X (U.S. dollars only)<br><br>**Constraints**: *Maximum Length*: `18` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank_account = BankAccount.new(
  type: 'type6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

