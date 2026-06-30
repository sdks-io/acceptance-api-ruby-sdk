
# Payment Information 31

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_type` | [`PaymentType22`](../../doc/models/payment-type-22.md) | Optional | - |
| `customer` | [`Customer42`](../../doc/models/customer-42.md) | Optional | - |
| `card` | [`Card105`](../../doc/models/card-105.md) | Optional | - |
| `brands` | [`Array[Brand24]`](../../doc/models/brand-24.md) | Optional | This array contains the supported brands. |
| `features` | [`Features24`](../../doc/models/features-24.md) | Optional | - |
| `invoice` | [`Invoice`](../../doc/models/invoice.md) | Optional | - |
| `network` | [`Network24`](../../doc/models/network-24.md) | Optional | - |
| `issuer_information` | [`IssuerInformation30`](../../doc/models/issuer-information-30.md) | Optional | - |
| `bank` | [`Bank13`](../../doc/models/bank-13.md) | Optional | - |
| `account_features` | [`AccountFeatures2`](../../doc/models/account-features-2.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument4`](../../doc/models/payment-instrument-4.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier27`](../../doc/models/instrument-identifier-27.md) | Optional | - |
| `shipping_address` | [`ShippingAddress4`](../../doc/models/shipping-address-4.md) | Optional | - |
| `fluid_data` | [`FluidData4`](../../doc/models/fluid-data-4.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information31 = PaymentInformation31.new(
  payment_type: PaymentType22.new(
    name: 'name6',
    type: 'type6',
    method: 'method0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customer: Customer42.new(
    customer_id: 'customerId4',
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  card: Card105.new(
    suffix: 'suffix4',
    prefix: 'prefix4',
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    start_month: 'startMonth6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  brands: [
    Brand24.new(
      type: 'type6',
      brand_name: 'brandName0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Brand24.new(
      type: 'type6',
      brand_name: 'brandName0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Brand24.new(
      type: 'type6',
      brand_name: 'brandName0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  features: Features24.new(
    account_funding_source: 'accountFundingSource0',
    account_funding_source_sub_type: 'accountFundingSourceSubType6',
    card_product: 'cardProduct8',
    message_type: 'messageType6',
    acceptance_level: 'acceptanceLevel8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

