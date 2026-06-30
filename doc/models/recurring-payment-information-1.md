
# Recurring Payment Information 1

*This model accepts additional fields of type Object.*

## Structure

`RecurringPaymentInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_type` | `String` | Optional | Indicates recurring amount type agreed by the cardholder<br>Valid Values :<br>1- Fixed amount recurring payment<br>2- Recurring payment with maximum amount<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
recurring_payment_information1 = RecurringPaymentInformation1.new(
  amount_type: 'amountType0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

