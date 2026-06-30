
# E Wallet 10

*This model accepts additional fields of type Object.*

## Structure

`EWallet10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `funding_source` | `String` | Optional | Payment mode for the transaction, possible values<br><br>- INSTANT_TRANSFER<br>- MANUAL_BANK_TRANSFER<br>- DELAYED_TRANSFER<br>- ECHECK<br><br>**Constraints**: *Maximum Length*: `24` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet10 = EWallet10.new(
  funding_source: 'fundingSource4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

