
# E Wallet 2

*This model accepts additional fields of type Object.*

## Structure

`EWallet2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `funding_source` | `String` | Optional | Payment mode for the authorization or order transaction.  INSTANT_TRANSFER  MANUAL_BANK_TRANSFER  DELAYED_TRANSFER  ECHECK  UNRESTRICTED (default)—this value is available only when configured by PayPal for the merchant. INSTANT<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet2 = EWallet2.new(
  funding_source: 'fundingSource0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

