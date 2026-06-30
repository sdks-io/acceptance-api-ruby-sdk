
# Amount Details 22

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refund_balance` | `String` | Optional | This field will carry the remaning amount which can be refunded.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details22 = AmountDetails22.new(
  refund_balance: 'refundBalance6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

