
# Amount Details 36

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails36`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total_amount` | `String` | Optional | This field defines the total order amount. |
| `currency` | `String` | Optional | This field defines the currency applicable to the order. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details36 = AmountDetails36.new(
  total_amount: '21',
  currency: 'USD',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

