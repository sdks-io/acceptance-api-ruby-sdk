
# Payment Information 8

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bank` | [`Bank1`](../../doc/models/bank-1.md) | Optional | - |
| `customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier2`](../../doc/models/instrument-identifier-2.md) | Optional | - |
| `shipping_address` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information8 = PaymentInformation8.new(
  bank: Bank1.new(
    account: Account2.new(
      corrected_account_number: 'correctedAccountNumber4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    corrected_routing_number: 'correctedRoutingNumber0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customer: Customer.new(
    customer_id: 'customerId4',
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_instrument: PaymentInstrument.new(
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  instrument_identifier: InstrumentIdentifier2.new(
    id: 'id4',
    state: 'state0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  shipping_address: ShippingAddress.new(
    id: 'id8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

