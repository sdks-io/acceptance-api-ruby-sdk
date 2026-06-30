
# Buyer Information 12

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_customer_id` | `String` | Optional | Your identifier for the customer.<br><br>**Constraints**: *Maximum Length*: `100` |
| `email` | `String` | Optional | Customer's primary email address, including the full domain name.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information12 = BuyerInformation12.new(
  merchant_customer_id: 'merchantCustomerID2',
  email: 'email0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

