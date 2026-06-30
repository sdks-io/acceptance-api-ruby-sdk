
# Links 14

*This model accepts additional fields of type Object.*

## Structure

`Links14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactions` | [`Array[Transaction]`](../../doc/models/transaction.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links14 = Links14.new(
  transactions: [
    Transaction.new(
      href: 'href0',
      method: 'method8',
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

