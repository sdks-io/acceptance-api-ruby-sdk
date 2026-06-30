
# Links 4

*This model accepts additional fields of type Object.*

## Structure

`Links4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self`](../../doc/models/self.md) | Optional | - |
| `void` | [`Void`](../../doc/models/void.md) | Optional | - |
| `refund` | [`Refund`](../../doc/models/refund.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links4 = Links4.new(
  mself: Self.new(
    href: 'href0',
    method: 'method8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  void: Void.new(
    href: 'href2',
    method: 'method6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  refund: Refund.new(
    href: 'href0',
    method: 'method2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

