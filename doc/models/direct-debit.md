
# Direct Debit

*This model accepts additional fields of type Object.*

## Structure

`DirectDebit`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mandate` | [`Mandate`](../../doc/models/mandate.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
direct_debit = DirectDebit.new(
  mandate: Mandate.new(
    clearing_date: 'clearingDate6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

