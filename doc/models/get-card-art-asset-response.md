
# Get Card Art Asset Response

Represents the Card Art Asset associated to the Network Token.

*This model accepts additional fields of type Object.*

## Structure

`GetCardArtAssetResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the Card Art Asset. |
| `type` | `String` | Optional | The type of Card Art Asset. |
| `provider` | `String` | Optional | The provider of the Card Art Asset. |
| `content` | [`Array[Content]`](../../doc/models/content.md) | Optional | Array of content objects representing the Card Art Asset. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
get_card_art_asset_response = GetCardArtAssetResponse.new(
  id: '84cfb836a0000859be62c766bdc9e510',
  type: 'cardArtCombined',
  provider: 'vts',
  content: [
    Content.new(
      type: 'type6',
      data: 'data4',
      width: 248,
      height: 156,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Content.new(
      type: 'type6',
      data: 'data4',
      width: 248,
      height: 156,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Content.new(
      type: 'type6',
      data: 'data4',
      width: 248,
      height: 156,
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

