
# Method 12

*This model accepts additional fields of type Object.*

## Structure

`Method12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | The payment channel that facilitates the transactions. This parameter can be used if the payment channels are listed on the merchant’s site, and the payment channel is known.<br><br>Possible Values:<br><br>#### Via PPRO<br><br>- `alfaVa`<br>- `kredivo`<br>- `consumerBarCode`<br>- `merchantQrCode`<br>- `dokuWallet` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
method12 = Method12.new(
  type: 'type2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

