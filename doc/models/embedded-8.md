
# Embedded 8

*This model accepts additional fields of type Object.*

## Structure

`Embedded8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `shipping_addresses` | [`Array[ShippingAddress16]`](../../doc/models/shipping-address-16.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded8 = Embedded8.new(
  shipping_addresses: [
    ShippingAddress16.new(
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
      id: 'id4',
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
    ShippingAddress16.new(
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
      id: 'id4',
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
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

