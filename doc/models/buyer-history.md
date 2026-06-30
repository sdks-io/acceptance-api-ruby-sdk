
# Buyer History

*This model accepts additional fields of type Object.*

## Structure

`BuyerHistory`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `customer_account` | [`CustomerAccount`](../../doc/models/customer-account.md) | Optional | - |
| `account_history` | [`AccountHistory`](../../doc/models/account-history.md) | Optional | - |
| `account_purchases` | `Integer` | Optional | Number of purchases with this cardholder account during the previous six months.<br>Recommended for Discover ProtectBuy. |
| `add_card_attempts` | `Integer` | Optional | Number of add card attempts in the last 24 hours.<br>Recommended for Discover ProtectBuy. |
| `prior_suspicious_activity` | `TrueClass \| FalseClass` | Optional | Indicates whether the merchant experienced suspicious activity (including previous fraud) on the account.<br>Recommended for Discover ProtectBuy. |
| `payment_account_history` | `String` | Optional | This only applies for NEW_ACCOUNT and EXISTING_ACCOUNT in creationHistory. Possible values are:<br><br>- PAYMENT_ACCOUNT_EXISTS<br>- PAYMENT_ACCOUNT_ADDED_NOW |
| `payment_account_date` | `Integer` | Optional | Date applicable only for PAYMENT_ACCOUNT_EXISTS in paymentAccountHistory |
| `transaction_count_day` | `Integer` | Optional | Number of transaction (successful or abandoned) for this cardholder account within the last 24 hours.<br>Recommended for Discover ProtectBuy. |
| `transaction_count_year` | `Integer` | Optional | Number of transaction (successful or abandoned) for this cardholder account within the last year.<br>Recommended for Discover ProtectBuy. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_history = BuyerHistory.new(
  customer_account: CustomerAccount.new(
    last_change_date: 'lastChangeDate8',
    creation_history: 'creationHistory6',
    modification_history: 'modificationHistory0',
    password_history: 'passwordHistory6',
    create_date: 'createDate2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_history: AccountHistory.new(
    first_use_of_shipping_address: false,
    shipping_address_usage_date: 'shippingAddressUsageDate0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_purchases: 84,
  add_card_attempts: 228,
  prior_suspicious_activity: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

