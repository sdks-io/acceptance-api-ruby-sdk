
# Self 24

*This model accepts additional fields of type Object.*

## Structure

`Self24`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the card art asset.<br>example: 'tms/v2/tokens/7020000000010603216/visa/assets/issuer-logo' |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self24 = Self24.new(
  href: 'href2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

