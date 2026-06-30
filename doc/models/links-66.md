
# Links 66

*This model accepts additional fields of type Object.*

## Structure

`Links66`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self65`](../../doc/models/self-65.md) | Optional, Read-only | - |
| `first` | [`First`](../../doc/models/first.md) | Optional, Read-only | - |
| `prev` | [`Prev`](../../doc/models/prev.md) | Optional, Read-only | - |
| `mnext` | [`Next`](../../doc/models/next.md) | Optional, Read-only | - |
| `last` | [`Last`](../../doc/models/last.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links66 = Links66.new(
  mself: Self65.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  first: First.new(
    href: 'href2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  prev: Prev.new(
    href: 'href8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  mnext: Next.new(
    href: 'href4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  last: Last.new(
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

