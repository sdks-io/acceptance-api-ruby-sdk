
# Customer Account

*This model accepts additional fields of type Object.*

## Structure

`CustomerAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `last_change_date` | `String` | Optional | Date the cardholder’s account was last changed.<br>This includes changes to the billing or shipping address, new payment accounts or new users added.<br>Recommended for Discover ProtectBuy.<br><br>**Constraints**: *Maximum Length*: `10` |
| `creation_history` | `String` | Optional | The values from the enum can be:<br><br>- GUEST<br>- NEW_ACCOUNT<br>- EXISTING_ACCOUNT |
| `modification_history` | `String` | Optional | This field is applicable only in case of EXISTING_ACCOUNT in creationHistory. Possible values:<br><br>- ACCOUNT_UPDATED_NOW<br>- ACCOUNT_UPDATED_PAST |
| `password_history` | `String` | Optional | This only applies for EXISTING_ACCOUNT in creationHistory.<br>The values from the enum can be:<br><br>- PASSWORD_CHANGED_NOW<br>- PASSWORD_CHANGED_PAST<br>- PASSWORD_NEVER_CHANGED |
| `create_date` | `String` | Optional | Date the cardholder opened the account.<br>Recommended for Discover ProtectBuy.<br>This only applies for EXISTING_ACCOUNT in creationHistory.<br><br>**Constraints**: *Maximum Length*: `10` |
| `password_change_date` | `String` | Optional | Date the cardholder last changed or reset password on account.<br>Recommended for Discover ProtectBuy.<br>This only applies for PASSWORD_CHANGED_PAST in passwordHistory.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer_account = CustomerAccount.new(
  last_change_date: 'lastChangeDate0',
  creation_history: 'creationHistory8',
  modification_history: 'modificationHistory2',
  password_history: 'passwordHistory8',
  create_date: 'createDate4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

