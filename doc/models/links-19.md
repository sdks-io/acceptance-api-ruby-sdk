
# Links 19

*This model accepts additional fields of type Object.*

## Structure

`Links19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self18`](../../doc/models/self-18.md) | Optional, Read-only | - |
| `payment_instruments` | [`PaymentInstruments`](../../doc/models/payment-instruments.md) | Optional, Read-only | - |
| `shipping_address` | [`ShippingAddress11`](../../doc/models/shipping-address-11.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links19 = Links19.new(
  mself: Self18.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_instruments: PaymentInstruments.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  shipping_address: ShippingAddress11.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

