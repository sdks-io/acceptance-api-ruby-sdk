
# E Wallet 5

*This model accepts additional fields of type Object.*

## Structure

`EWallet5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Valid Values:<br><br>- CreditCard<br>- BankTransfer<br>- MobileTransfer<br>- KakaoMoney<br>- NaverPayPoint<br><br>**Constraints**: *Maximum Length*: `30` |
| `funding_source` | `String` | Optional | Valid Values:<br><br>- PAYCO<br>- Kakaopay<br>- NaverPay<br>- SSG Pay<br>- L.Pay<br>- Apple Pay<br>- TOSS Pay<br>- Samsung Pay<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet5 = EWallet5.new(
  name: 'name0',
  funding_source: 'fundingSource4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

