
# Bill to 12

*This model accepts additional fields of type Object.*

## Structure

`BillTo12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Company Name.<br><br>**Constraints**: *Maximum Length*: `87` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bill_to12 = BillTo12.new(
  name: 'name6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

