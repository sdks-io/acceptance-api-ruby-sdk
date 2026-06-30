
# Amex Additional Amount

*This model accepts additional fields of type Object.*

## Structure

`AmexAdditionalAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Additional amount type. This field is supported only for **American Express Direct**.<br><br>**Constraints**: *Maximum Length*: `3` |
| `amount` | `String` | Optional | Additional amount. This field is supported only for **American Express Direct**.<br><br>**Constraints**: *Maximum Length*: `12` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amex_additional_amount = AmexAdditionalAmount.new(
  code: 'code2',
  amount: 'amount6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

