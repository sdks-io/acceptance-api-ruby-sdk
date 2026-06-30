
# Method 2

*This model accepts additional fields of type Object.*

## Structure

`Method2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | A Payment Type is enabled through a Method. Examples: Visa, Master Card, ApplePay, iDeal, 7Eleven, alfamart, bofaPayByBank, payToPayByBank, etc<br><br>For Japan Payment Processing Valid Values:<br><br>- 1 Banking Data<br>- 2 Authorization Data<br><br>#### Via KCP<br><br>- `KCP` : Local Card, Bank Transfer and Carrier Billing.<br>- `PAYCO`<br>- `KAKAOPAY`<br>- `NAVERPAY` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
method2 = Method2.new(
  name: 'name6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

