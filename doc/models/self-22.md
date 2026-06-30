
# Self 22

*This model accepts additional fields of type Object.*

## Structure

`Self22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the card art asset.<br>example: 'tms/v2/tokens/7020000000010603216/visa/assets/card-art-combined' |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self22 = Self22.new(
  href: 'href2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

