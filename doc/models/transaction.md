
# Transaction

*This model accepts additional fields of type Object.*

## Structure

`Transaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional | Self link for this request |
| `method` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
transaction = Transaction.new(
  href: '/tss/v2/transactions/5289798134206292501013',
  method: 'method8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

