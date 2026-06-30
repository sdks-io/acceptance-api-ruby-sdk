
# Token Information 2

*This model accepts additional fields of type Object.*

## Structure

`TokenInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customer` | [`Customer4`](../../doc/models/customer-4.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument4`](../../doc/models/payment-instrument-4.md) | Optional | - |
| `shipping_address` | [`ShippingAddress4`](../../doc/models/shipping-address-4.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier27`](../../doc/models/instrument-identifier-27.md) | Optional | - |
| `jti` | `String` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV). |
| `transient_token_jwt` | `String` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_information2 = TokenInformation2.new(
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
  instrument_identifier: InstrumentIdentifier27.new(
    id: 'id4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  jti: 'jti0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

