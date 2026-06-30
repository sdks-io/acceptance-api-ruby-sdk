
# Tokenized Information

*This model accepts additional fields of type Object.*

## Structure

`TokenizedInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `requestor_id` | `String` | Optional | Value that identifies your business and indicates that the cardholder’s account number is tokenized. This value<br>is assigned by the token service provider and is unique within the token service provider’s database.<br><br>**Note** This field is supported only through **VisaNet** and **FDC Nashville Global**.<br><br>**Constraints**: *Maximum Length*: `11` |
| `transaction_type` | `String` | Optional | Type of transaction that provided the token data. This value does not specify the token service provider; it<br>specifies the entity that provided you with information about the token.<br><br>Set the value for this field to 1. An application on the customer’s mobile device provided the token data.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tokenized_information = TokenizedInformation.new(
  requestor_id: 'requestorID8',
  transaction_type: 'transactionType4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

