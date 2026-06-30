
# Shipping Address List for Customer

A paginated container of Shipping Addresses.

*This model accepts additional fields of type Object.*

## Structure

`ShippingAddressListForCustomer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `links` | [`Links66`](../../doc/models/links-66.md) | Optional, Read-only | - |
| `offset` | `Integer` | Optional, Read-only | The offset parameter supplied in the request.<br><br>**Default**: `0` |
| `limit` | `Integer` | Optional, Read-only | The limit parameter supplied in the request.<br><br>**Default**: `20` |
| `count` | `Integer` | Optional, Read-only | The number of Shipping Addresses returned in the array. |
| `total` | `Integer` | Optional, Read-only | The total number of Shipping Addresses associated with the Customer. |
| `embedded` | [`Embedded8`](../../doc/models/embedded-8.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
shipping_address_list_for_customer = ShippingAddressListForCustomer.new(
  links: Links66.new(
    mself: Self65.new(
      href: 'href0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    first: First.new(
      href: 'href2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    prev: Prev.new(
      href: 'href8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    mnext: Next.new(
      href: 'href4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    last: Last.new(
      href: 'href2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  offset: 0,
  limit: 20,
  count: 1,
  total: 1,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

