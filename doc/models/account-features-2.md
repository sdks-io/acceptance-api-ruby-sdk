
# Account Features 2

*This model accepts additional fields of type Object.*

## Structure

`AccountFeatures2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `balance_amount` | `String` | Optional | Remaining balance on the account.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `12` |
| `previous_balance_amount` | `String` | Optional | Remaining balance on the account.<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `12` |
| `currency` | `String` | Optional | Currency of the remaining balance on the account. For the possible values, see the [ISO Standard Currency Codes.](<br><br>Returned by authorization service.<br><br>#### PIN debit<br><br>Currency of the remaining balance on the prepaid card.<br><br>Returned by PIN debit purchase.<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account_features2 = AccountFeatures2.new(
  balance_amount: 'balanceAmount0',
  previous_balance_amount: 'previousBalanceAmount2',
  currency: 'currency8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

