
# Links 20

*This model accepts additional fields of type Object.*

## Structure

`Links20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self19`](../../doc/models/self-19.md) | Optional, Read-only | - |
| `customer` | [`Self18`](../../doc/models/self-18.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links20 = Links20.new(
  mself: Self19.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customer: Self18.new(
    href: 'href2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

