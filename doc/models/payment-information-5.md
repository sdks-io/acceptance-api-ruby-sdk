
# Payment Information 5

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card4`](../../doc/models/card-4.md) | Optional | - |
| `bank` | [`Bank2`](../../doc/models/bank-2.md) | Optional | - |
| `tokenized_card` | [`TokenizedCard`](../../doc/models/tokenized-card.md) | Optional | - |
| `fluid_data` | [`FluidData`](../../doc/models/fluid-data.md) | Optional | - |
| `customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier`](../../doc/models/instrument-identifier.md) | Optional | - |
| `shipping_address` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `legacy_token` | [`LegacyToken`](../../doc/models/legacy-token.md) | Optional | - |
| `payment_type` | [`PaymentType3`](../../doc/models/payment-type-3.md) | Optional | - |
| `e_wallet` | [`EWallet2`](../../doc/models/e-wallet-2.md) | Optional | - |
| `payment_account_reference` | [`PaymentAccountReference`](../../doc/models/payment-account-reference.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information5 = PaymentInformation5.new(
  card: Card4.new(
    number: 'number6',
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    type: 'type4',
    account_encoder_id: 'accountEncoderId8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bank: Bank2.new(
    account: Account3.new(
      type: 'type0',
      number: 'number8',
      encoder_id: 'encoderId4',
      check_number: 'checkNumber6',
      check_image_reference_number: 'checkImageReferenceNumber2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    routing_number: 'routingNumber0',
    iban: 'iban2',
    swift_code: 'swiftCode0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_card: TokenizedCard.new(
    number: 'number2',
    expiration_month: 'expirationMonth0',
    expiration_year: 'expirationYear4',
    type: 'type0',
    cryptogram: 'cryptogram0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  fluid_data: FluidData.new(
    key_serial_number: 'keySerialNumber4',
    descriptor: 'descriptor0',
    value: 'value0',
    encoding: 'encoding0',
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
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

