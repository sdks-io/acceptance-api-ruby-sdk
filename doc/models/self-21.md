
# Self 21

*This model accepts additional fields of type Object.*

## Structure

`Self21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Tokenized Card.<br>example: 'tms/v2/tokenized-cards/7010000000016241111' |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self21 = Self21.new(
  href: 'href0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

