
# Fraud Marking Information

*This model accepts additional fields of type Object.*

## Structure

`FraudMarkingInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reason` | `String` | Optional | Reason for adding the transaction to the negative list. This field can contain one of the following values:<br><br>- fraud_chargeback: You have received a fraudrelated chargeback for the transaction.<br>- non_fraud_chargeback: You have received a non-fraudulent chargeback for the transaction.<br>- suspected: You believe that you will probably receive a chargeback for the transaction.<br>- creditback: You issued a refund to the customer to avoid a chargeback for the transaction. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
fraud_marking_information = FraudMarkingInformation.new(
  reason: 'reason6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

