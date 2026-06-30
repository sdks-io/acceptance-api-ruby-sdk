
# E Wallet 6

*This model accepts additional fields of type Object.*

## Structure

`EWallet6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account_id` | `String` | Optional | The ID of the customer, passed in the return_url field by PayPal after customer approval.<br><br>**Constraints**: *Maximum Length*: `30` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
e_wallet6 = EWallet6.new(
  account_id: 'accountId8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

