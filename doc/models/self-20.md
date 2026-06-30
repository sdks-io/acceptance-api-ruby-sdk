
# Self 20

*This model accepts additional fields of type Object.*

## Structure

`Self20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Instrument Identifier. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self20 = Self20.new(
  href: 'tms/v1/instrumentidentifiers/7010000000016241111',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

