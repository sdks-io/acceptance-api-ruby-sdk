
# Brand Logo Asset 2

*This model accepts additional fields of type Object.*

## Structure

`BrandLogoAsset2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the asset |
| `links` | [`Links24`](../../doc/models/links-24.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
brand_logo_asset2 = BrandLogoAsset2.new(
  id: 'id0',
  links: Links24.new(
    mself: Self23.new(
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

