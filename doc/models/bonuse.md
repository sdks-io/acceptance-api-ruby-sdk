
# Bonuse

*This model accepts additional fields of type Object.*

## Structure

`Bonuse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `month` | `String` | Optional | This value is a 2-digit code indicating the first bonus month. Valid value from 1 to 12.<br><br>**Constraints**: *Maximum Length*: `2` |
| `amount` | `String` | Optional | This value contains the bonus amount of the first month. Maximum value without decimal 99999999.<br><br>**Constraints**: *Maximum Length*: `8` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bonuse = Bonuse.new(
  month: 'month8',
  amount: 'amount0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

