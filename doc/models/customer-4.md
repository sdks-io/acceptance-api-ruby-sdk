
# Customer 4

*This model accepts additional fields of type Object.*

## Structure

`Customer4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Unique identifier for the Customer token that was created as part of a bundled TOKEN_CREATE action.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer4 = Customer4.new(
  id: 'id4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

