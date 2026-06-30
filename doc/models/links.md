
# Links

*This model accepts additional fields of type Object.*

## Structure

`Links`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self`](../../doc/models/self.md) | Optional | - |
| `reversal` | [`Reversal1`](../../doc/models/reversal-1.md) | Optional | - |
| `capture` | [`Capture`](../../doc/models/capture.md) | Optional | - |
| `customer` | [`Customer1`](../../doc/models/customer-1.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument2`](../../doc/models/payment-instrument-2.md) | Optional | - |
| `shipping_address` | [`ShippingAddress2`](../../doc/models/shipping-address-2.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier1`](../../doc/models/instrument-identifier-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links = Links.new(
  mself: Self.new(
    href: 'href0',
    method: 'method8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  reversal: Reversal1.new(
    href: 'href6',
    method: 'method2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  capture: Capture.new(
    href: 'href2',
    method: 'method6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customer: Customer1.new(
    href: 'href2',
    method: 'method6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_instrument: PaymentInstrument2.new(
    href: 'href2',
    method: 'method6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

