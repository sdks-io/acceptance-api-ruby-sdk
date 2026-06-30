
# E Wallet

*This model accepts additional fields of type Object.*

## Structure

`EWallet`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | The ID of the customer, passed in the return_url field by PayPal after customer approval.<br><br>**Constraints**: *Maximum Length*: `26` |
| `funding_source` | `String` | Optional | Payment method for the unit purchase.<br>Possible values:<br><br>- `UNRESTRICTED (default)—this value is only available if configured by PayPal for the merchant.`<br>- `INSTANT`<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet = EWallet.new(
  account_id: 'accountId2',
  funding_source: 'fundingSource6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

