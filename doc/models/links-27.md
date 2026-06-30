
# Links 27

*This model accepts additional fields of type Object.*

## Structure

`Links27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self26`](../../doc/models/self-26.md) | Optional, Read-only | - |
| `customer` | [`Customer15`](../../doc/models/customer-15.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links27 = Links27.new(
  mself: Self26.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  customer: Customer15.new(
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

