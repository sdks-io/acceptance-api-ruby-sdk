
# Account 2

*This model accepts additional fields of type Object.*

## Structure

`Account2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `corrected_account_number` | `String` | Optional | Corrected account number from the ACH verification service.<br><br>**Constraints**: *Maximum Length*: `17` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account2 = Account2.new(
  corrected_account_number: 'correctedAccountNumber6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

