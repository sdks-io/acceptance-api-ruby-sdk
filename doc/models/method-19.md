
# Method 19

*This model accepts additional fields of type Object.*

## Structure

`Method19`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | A Payment Type is enabled through a Method. Examples: Visa, Master Card, ApplePay, iDeal, 7Eleven, alfamart, etc<br><br>#### Via PayPal ptsV2CreateOrderPost201Response<br><br>- 'payPal'<br>- 'venmo' |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
method19 = Method19.new(
  name: 'name6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

