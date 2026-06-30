
# Self 13

*This model accepts additional fields of type Object.*

## Structure

`Self13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional | - |
| `method` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
self13 = Self13.new(
  href: '/pts/v1/transaction-batches',
  method: 'GET',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

