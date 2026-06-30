
# Patch Customers Shipping Address Response

*This model accepts additional fields of type Object.*

## Structure

`PatchCustomersShippingAddressResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `links` | [`Links27`](../../doc/models/links-27.md) | Optional, Read-only | - |
| `id` | `String` | Optional | The Id of the Shipping Address Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `default` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether customer shipping address is the dafault.<br>Possible Values:<br><br>- `true`: Shipping Address is customer's default.<br>- `false`: Shipping Address is not customer's default. |
| `ship_to` | [`ShipTo14`](../../doc/models/ship-to-14.md) | Optional | - |
| `metadata` | [`Metadata4`](../../doc/models/metadata-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
patch_customers_shipping_address_response = PatchCustomersShippingAddressResponse.new(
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
  id: 'id2',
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
```

