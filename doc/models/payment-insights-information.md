
# Payment Insights Information

*This model accepts additional fields of type Object.*

## Structure

`PaymentInsightsInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `response_insights` | [`ResponseInsights`](../../doc/models/response-insights.md) | Optional | - |
| `orchestration` | [`Orchestration`](../../doc/models/orchestration.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_insights_information = PaymentInsightsInformation.new(
  response_insights: ResponseInsights.new(
    category: 'category2',
    category_code: 'categoryCode4',
    processor_raw_name: 'processorRawName4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  orchestration: Orchestration.new(
    info_codes: [
      'infoCodes0'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

