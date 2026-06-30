
# Refund Options 2

*This model accepts additional fields of type Object.*

## Structure

`RefundOptions2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | Must be set to `pow` for Mastercard Gaming Payment of Winnings tranactions. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
refund_options2 = RefundOptions2.new(
  reason: 'reason2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

