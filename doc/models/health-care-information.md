
# Health Care Information

*This model accepts additional fields of type Object.*

## Structure

`HealthCareInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`Array[AmountDetails1]`](../../doc/models/amount-details-1.md) | Optional | array for Healthcare fields |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
health_care_information = HealthCareInformation.new(
  amount_details: [
    AmountDetails1.new(
      amount_type: 'amountType2',
      amount: 'amount2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    AmountDetails1.new(
      amount_type: 'amountType2',
      amount: 'amount2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    AmountDetails1.new(
      amount_type: 'amountType2',
      amount: 'amount2',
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

