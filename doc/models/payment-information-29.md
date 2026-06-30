
# Payment Information 29

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation29`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_type` | [`PaymentType11`](../../doc/models/payment-type-11.md) | Optional | - |
| `tokenized_payment_method` | [`TokenizedPaymentMethod`](../../doc/models/tokenized-payment-method.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information29 = PaymentInformation29.new(
  payment_type: PaymentType11.new(
    name: 'name6',
    method: Method2.new(
      name: 'name6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_payment_method: TokenizedPaymentMethod.new(
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

