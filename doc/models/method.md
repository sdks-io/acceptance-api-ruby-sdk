
# Method

*This model accepts additional fields of type Object.*

## Structure

`Method`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | A Payment Type is enabled through a Method. Examples: Visa, Master Card, ApplePay, iDeal, 7Eleven, alfamart, bofaPayByBank, payToPayByBank, etc<br><br>For Japan Payment Processing Valid Values:<br><br>- 1 Banking Data<br>- 2 Authorization Data<br><br>#### Via KCP<br><br>- `KCP` : Local Card, Bank Transfer and Carrier Billing.<br>- `PAYCO`<br>- `KAKAOPAY`<br>- `NAVERPAY` |
| `type` | `String` | Optional | The payment channel that facilitates the transactions. This parameter can be used if the payment channels are listed on the merchant’s site, and the payment channel is known.<br><br>Possible Values:<br><br>#### Via PPRO<br><br>- `alfaVa`<br>- `kredivo`<br>- `consumerBarCode`<br>- `merchantQrCode`<br>- `dokuWallet` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
method = Method.new(
  name: 'name6',
  type: 'type4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

