
# Embedded

Additional resources for the Customer.

*This model accepts additional fields of type Object.*

## Structure

`Embedded`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `default_payment_instrument` | [`DefaultPaymentInstrument1`](../../doc/models/default-payment-instrument-1.md) | Optional, Read-only | - |
| `default_shipping_address` | [`DefaultShippingAddress1`](../../doc/models/default-shipping-address-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded = Embedded.new(
  default_payment_instrument: DefaultPaymentInstrument1.new(
    links: Links20.new(
      mself: Self19.new(
        href: 'href0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      customer: Self18.new(
        href: 'href2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    id: 'id4',
    object: 'object2',
    default: false,
    state: 'state0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  default_shipping_address: DefaultShippingAddress1.new(
    links: Links27.new(
      mself: Self26.new(
        href: 'href0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      customer: Customer15.new(
        href: 'href2',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    id: 'id8',
    default: false,
    ship_to: ShipTo14.new(
      first_name: 'firstName0',
      last_name: 'lastName8',
      company: 'company4',
      address1: 'address12',
      address2: 'address26',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    metadata: Metadata4.new(
      creator: 'creator4',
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

