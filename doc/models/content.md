
# Content

*This model accepts additional fields of type Object.*

## Structure

`Content`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | The MIME type of the Asset. |
| `data` | `String` | Optional | The base64-encoded data of the Asset. |
| `width` | `Integer` | Optional | The width of the Asset in pixels. |
| `height` | `Integer` | Optional | The height of the Asset in pixels. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
content = Content.new(
  type: 'image/png',
  data: 'iVBORw0KGgoAAAANSUhEUgAA...',
  width: 1536,
  height: 969,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

