
# E Wallet 8

*This model accepts additional fields of type Object.*

## Structure

`EWallet8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | The ID of the customer, passed in the return_url field by PayPal after customer approval.<br><br>**Constraints**: *Maximum Length*: `26` |
| `funding_source` | `String` | Optional | Payment mode for the authorization or order transaction.  INSTANT_TRANSFER  MANUAL_BANK_TRANSFER  DELAYED_TRANSFER  ECHECK  UNRESTRICTED (default)—this value is available only when configured by PayPal for the merchant. INSTANT<br><br>**Constraints**: *Maximum Length*: `30` |
| `funding_source_sale` | `String` | Optional | Payment method for the unit purchase.<br>Possible values:<br><br>- `UNRESTRICTED (default)—this value is only available if configured by PayPal for the merchant.`<br>- `INSTANT`<br><br>**Constraints**: *Maximum Length*: `30` |
| `user_name` | `String` | Optional | The Venmo user name chosen by the user, also know as a Venmo handle. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet8 = EWallet8.new(
  account_id: 'accountId2',
  funding_source: 'fundingSource6',
  funding_source_sale: 'fundingSourceSale8',
  user_name: 'userName4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

