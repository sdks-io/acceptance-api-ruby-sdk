
# Merchant Information 14

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor`](../../doc/models/merchant-descriptor.md) | Optional | - |
| `cancel_url` | `String` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `success_url` | `String` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `failure_url` | `String` | Optional | customer would be redirected to this url based on the decision of the transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `note_to_buyer` | `String` | Optional | Free-form text field.<br><br>**Constraints**: *Maximum Length*: `25` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information14 = MerchantInformation14.new(
  merchant_descriptor: MerchantDescriptor.new(
    name: 'name2',
    alternate_name: 'alternateName0',
    contact: 'contact0',
    address1: 'address10',
    locality: 'locality2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  cancel_url: 'cancelUrl4',
  success_url: 'successUrl0',
  failure_url: 'failureUrl8',
  note_to_buyer: 'noteToBuyer6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

