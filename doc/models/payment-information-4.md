
# Payment Information 4

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `card` | [`Card3`](../../doc/models/card-3.md) | Optional | - |
| `payment_type` | [`PaymentType2`](../../doc/models/payment-type-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information4 = PaymentInformation4.new(
  customer: Customer.new(
    customer_id: 'customerId4',
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  card: Card3.new(
    source_account_type: 'sourceAccountType0',
    source_account_type_details: 'sourceAccountTypeDetails0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_type: PaymentType2.new(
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

