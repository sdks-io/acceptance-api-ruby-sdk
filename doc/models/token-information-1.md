
# Token Information 1

*This model accepts additional fields of type Object.*

## Structure

`TokenInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrumentidentifier_new` | `TrueClass \| FalseClass` | Optional | A value of true means the card number or bank account used to create an Instrument Identifier was new and did not already exist in the token vault.<br>A value of false means the card number or bank account used to create an Instrument Identifier already existed in the token vault. |
| `customer` | [`Customer4`](../../doc/models/customer-4.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument4`](../../doc/models/payment-instrument-4.md) | Optional | - |
| `shipping_address` | [`ShippingAddress4`](../../doc/models/shipping-address-4.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier3`](../../doc/models/instrument-identifier-3.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_information1 = TokenInformation1.new(
  instrumentidentifier_new: false,
  customer: Customer4.new(
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_instrument: PaymentInstrument4.new(
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  shipping_address: ShippingAddress4.new(
    id: 'id8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  instrument_identifier: InstrumentIdentifier3.new(
    id: 'id4',
    state: 'state0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

