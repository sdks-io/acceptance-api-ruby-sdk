
# Payment Information 9

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_type` | [`PaymentType3`](../../doc/models/payment-type-3.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information9 = PaymentInformation9.new(
  payment_type: PaymentType3.new(
    name: 'name6',
    sub_type_name: 'subTypeName0',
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

