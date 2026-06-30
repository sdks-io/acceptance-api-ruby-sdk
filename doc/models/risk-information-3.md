
# Risk Information 3

*This model accepts additional fields of type Object.*

## Structure

`RiskInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `profile` | [`Profile3`](../../doc/models/profile-3.md) | Optional | - |
| `event_type` | `String` | Optional | Specifies one of the following types of events:<br><br>- login<br>- account_creation<br>- account_update<br>  For regular payment transactions, do not send this field.<br><br>**Constraints**: *Maximum Length*: `255` |
| `buyer_history` | [`BuyerHistory`](../../doc/models/buyer-history.md) | Optional | - |
| `auxiliary_data` | [`Array[AuxiliaryDatum]`](../../doc/models/auxiliary-datum.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
risk_information3 = RiskInformation3.new(
  profile: Profile3.new(
    name: 'name0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  event_type: 'eventType8',
  buyer_history: BuyerHistory.new(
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
    account_purchases: 26,
    add_card_attempts: 170,
    prior_suspicious_activity: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  auxiliary_data: [
    AuxiliaryDatum.new(
      key: 'key6',
      value: 'value8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

