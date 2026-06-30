
# Account 14

*This model accepts additional fields of type Object.*

## Structure

`Account14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | The account number of the sender. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
account14 = Account14.new(
  number: 'number2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

