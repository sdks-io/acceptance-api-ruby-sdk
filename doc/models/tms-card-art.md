
# Tms Card Art

Card art associated with the tokenized card.

*This model accepts additional fields of type Object.*

## Structure

`TmsCardArt`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `foreground_color` | `String` | Optional, Read-only | Card foreground color. |
| `combined_asset` | [`CombinedAsset2`](../../doc/models/combined-asset-2.md) | Optional, Read-only | - |
| `brand_logo_asset` | [`BrandLogoAsset2`](../../doc/models/brand-logo-asset-2.md) | Optional, Read-only | - |
| `issuer_logo_asset` | [`IssuerLogoAsset2`](../../doc/models/issuer-logo-asset-2.md) | Optional, Read-only | - |
| `icon_asset` | [`IconAsset2`](../../doc/models/icon-asset-2.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tms_card_art = TmsCardArt.new(
  foreground_color: 'foregroundColor8',
  combined_asset: CombinedAsset2.new(
    id: 'id2',
    links: Links23.new(
      mself: Self22.new(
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
  ),
  brand_logo_asset: BrandLogoAsset2.new(
    id: 'id6',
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
  ),
  issuer_logo_asset: IssuerLogoAsset2.new(
    id: 'id4',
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
  ),
  icon_asset: IconAsset2.new(
    id: 'id8',
    links: Links26.new(
      mself: Self25.new(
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

