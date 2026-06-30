
# Icon Asset

Icon card art asset associated with the tokenized card.

*This model accepts additional fields of type Object.*

## Structure

`IconAsset`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the asset |
| `links` | [`Links26`](../../doc/models/links-26.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
icon_asset = IconAsset.new(
  id: 'id4',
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
)
```

