
# Combined Asset

Combined card art asset associated with the tokenized card.

*This model accepts additional fields of type Object.*

## Structure

`CombinedAsset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the asset |
| `links` | [`Links23`](../../doc/models/links-23.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
combined_asset = CombinedAsset.new(
  id: 'id8',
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
)
```

