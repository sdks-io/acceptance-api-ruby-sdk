
# Issuer Logo Asset 2

*This model accepts additional fields of type Object.*

## Structure

`IssuerLogoAsset2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the asset |
| `links` | [`Links25`](../../doc/models/links-25.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer_logo_asset2 = IssuerLogoAsset2.new(
  id: 'id0',
  links: Links25.new(
    mself: Self24.new(
      href: 'href0',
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

