
# Aggregator Information 1

*This model accepts additional fields of type Object.*

## Structure

`AggregatorInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aggregator_id` | `String` | Optional | Value that identifies you as a payment aggregator. Get this value from the<br>processor.<br><br>#### Visa Acceptance through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR6<br>- Position: 95-105<br>- Field: Payment Facilitator ID<br><br>This field is supported for Visa, Mastercard and Discover Transactions.<br><br>**FDC Compass**\<br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `20` |
| `name` | `String` | Optional | Your payment aggregator business name.<br><br>**American Express Direct**\<br>The maximum length of the aggregator name depends on the length of the sub-merchant name. The combined length for both values must not exceed 36 characters.\<br><br>#### Visa Acceptance through VisaNet<br><br>With American Express, the maximum length of the aggregator name depends on the length of the sub-merchant name. The combined length for both values must not exceed 36 characters. The value for this field does not map to the TC 33 capture file5.<br><br>**FDC Compass**\<br>This value must consist of uppercase characters.<br><br>**Constraints**: *Maximum Length*: `37` |
| `sub_merchant` | [`SubMerchant1`](../../doc/models/sub-merchant-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
aggregator_information1 = AggregatorInformation1.new(
  aggregator_id: 'aggregatorId2',
  name: 'name2',
  sub_merchant: SubMerchant1.new(
    name: 'name6',
    address1: 'address16',
    locality: 'locality4',
    administrative_area: 'administrativeArea2',
    postal_code: 'postalCode2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

