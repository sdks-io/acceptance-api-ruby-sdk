
# Amount Details 6

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `service_fee_amount` | `String` | Optional | Service fee. Required for service fee transactions.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details6 = AmountDetails6.new(
  service_fee_amount: 'serviceFeeAmount8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

