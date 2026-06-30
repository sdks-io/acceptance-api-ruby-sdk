
# Metadata 2

Metadata associated with the tokenized card.

*This model accepts additional fields of type Object.*

## Structure

`Metadata2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card_art` | [`CardArt`](../../doc/models/card-art.md) | Optional, Read-only | - |
| `issuer` | [`Issuer1`](../../doc/models/issuer-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
metadata2 = Metadata2.new(
  card_art: CardArt.new(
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
  ),
  issuer: Issuer1.new(
    name: 'name0',
    short_description: 'shortDescription6',
    long_description: 'longDescription0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

