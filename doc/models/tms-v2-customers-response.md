
# Tms V2 Customers Response

*This model accepts additional fields of type Object.*

## Structure

`TmsV2CustomersResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `links` | [`Links19`](../../doc/models/links-19.md) | Optional, Read-only | - |
| `id` | `String` | Optional | The Id of the Customer Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `object_information` | [`ObjectInformation`](../../doc/models/object-information.md) | Optional | - |
| `buyer_information` | [`BuyerInformation12`](../../doc/models/buyer-information-12.md) | Optional | - |
| `client_reference_information` | [`ClientReferenceInformation42`](../../doc/models/client-reference-information-42.md) | Optional | - |
| `merchant_defined_information` | [`Array[MerchantDefinedInformation7]`](../../doc/models/merchant-defined-information-7.md) | Optional | Object containing the custom data that the merchant defines. |
| `default_payment_instrument` | [`DefaultPaymentInstrument`](../../doc/models/default-payment-instrument.md) | Optional | - |
| `default_shipping_address` | [`DefaultShippingAddress`](../../doc/models/default-shipping-address.md) | Optional | - |
| `metadata` | [`Metadata`](../../doc/models/metadata.md) | Optional, Read-only | - |
| `embedded` | [`Embedded4`](../../doc/models/embedded-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tms_v2_customers_response = TmsV2CustomersResponse.new(
  links: Links19.new(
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
  ),
  id: 'id0',
  object_information: ObjectInformation.new(
    title: 'title0',
    comment: 'comment8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  buyer_information: BuyerInformation12.new(
    merchant_customer_id: 'merchantCustomerID6',
    email: 'email6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  client_reference_information: ClientReferenceInformation42.new(
    code: 'code4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

