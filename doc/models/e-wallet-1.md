
# E Wallet 1

*This model accepts additional fields of type Object.*

## Structure

`EWallet1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `funding_source` | `String` | Optional | Payment mode for the reference transaction.<br>Possible values:<br><br>- `INSTANT_TRANSFER`<br>- `MANUAL_BANK_TRANSFER`<br>- `DELAYED_TRANSFER`<br>- `ECHECK`<br><br>**Constraints**: *Maximum Length*: `30` |
| `account_id` | `String` | Optional | The ID of the customer, passed in the return_url field by PayPal after customer approval.<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet1 = EWallet1.new(
  funding_source: 'fundingSource6',
  account_id: 'accountId0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

