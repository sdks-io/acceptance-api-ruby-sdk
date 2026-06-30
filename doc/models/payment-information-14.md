
# Payment Information 14

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customer` | [`Customer10`](../../doc/models/customer-10.md) | Optional | - |
| `payment_type` | [`PaymentType11`](../../doc/models/payment-type-11.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information14 = PaymentInformation14.new(
  customer: Customer10.new(
    customer_id: 'customerId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

