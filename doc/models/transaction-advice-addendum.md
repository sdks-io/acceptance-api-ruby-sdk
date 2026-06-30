
# Transaction Advice Addendum

*This model accepts additional fields of type Object.*

## Structure

`TransactionAdviceAddendum`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | `String` | Optional | Four Transaction Advice Addendum (TAA) fields. These fields are used to display descriptive information<br>about a transaction on the customer’s American Express card statement. When you send TAA fields, start<br>with amexdata_taa1, then ...taa2, and so on. Skipping a TAA field causes subsequent TAA fields to be<br>ignored.<br><br>To use these fields, contact Visa Acceptance Customer Support to have your account enabled for this feature.<br><br>**Constraints**: *Maximum Length*: `40` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction_advice_addendum = TransactionAdviceAddendum.new(
  data: 'data6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

