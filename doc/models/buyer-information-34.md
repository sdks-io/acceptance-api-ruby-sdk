
# Buyer Information 34

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation34`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_customer_id` | `String` | Optional | Your identifier for the customer.<br><br>When a subscription or customer profile is being created, the maximum length for this field for most processors is 30. Otherwise, the maximum length is 100.<br><br>#### Comercio Latino<br><br>For recurring payments in Mexico, the value is the customer’s contract number.<br>Note Before you request the authorization, you must inform the issuer of the customer contract numbers that will be used for recurring transactions.<br><br>#### Worldpay VAP<br><br>For a follow-on credit with Worldpay VAP, Visa Acceptance checks the following locations, in the order<br>given, for a customer account ID value and uses the first value it finds:<br><br>1. `customer_account_id` value in the follow-on credit request<br>2. Customer account ID value that was used for the capture that is being credited<br>3. Customer account ID value that was used for the original authorization<br>   If a customer account ID value cannot be found in any of these locations, then no value is used.<br><br>**Constraints**: *Maximum Length*: `100` |
| `hashed_password` | `String` | Optional | The merchant's password that Visa Acceptance hashes and stores as a hashed password.<br><br>**Constraints**: *Maximum Length*: `100` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information34 = BuyerInformation34.new(
  merchant_customer_id: 'merchantCustomerId6',
  hashed_password: 'hashedPassword6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

