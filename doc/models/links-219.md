
# Links 219

*This model accepts additional fields of type Object.*

## Structure

`Links219`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self`](../../doc/models/self.md) | Optional | - |
| `related_transactions` | [`Array[RelatedTransaction]`](../../doc/models/related-transaction.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links219 = Links219.new(
  mself: Self.new(
    href: 'href0',
    method: 'method8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  related_transactions: [
    RelatedTransaction.new(
      href: 'href8',
      method: 'method0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    RelatedTransaction.new(
      href: 'href8',
      method: 'method0',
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

