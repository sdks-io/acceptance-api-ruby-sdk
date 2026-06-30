
# Method 1

*This model accepts additional fields of type Object.*

## Structure

`Method1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Identifier for the payment type |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
method1 = Method1.new(
  name: 'name6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

