
# Japan Payment Options 1

*This model accepts additional fields of type Object.*

## Structure

`JapanPaymentOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_method` | `String` | Optional | This value is a 2-digit code indicating the payment method.<br>Use Payment Method Code value that applies to the tranasction.<br><br>- 10 (One-time payment)<br>- 21, 22, 23, 24  (Bonus(one-time)payment)<br>- 61 (Installment payment)<br>- 31, 32, 33, 34  (Integrated (Bonus + Installment)payment)<br>- 80 (Revolving payment)<br><br>**Constraints**: *Maximum Length*: `2` |
| `installments` | `String` | Optional | Number of Installments. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
japan_payment_options1 = JapanPaymentOptions1.new(
  payment_method: 'paymentMethod0',
  installments: 'installments2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

