
# Risk Information 2

*This model accepts additional fields of type Object.*

## Structure

`RiskInformation2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processor_results` | [`ProcessorResults1`](../../doc/models/processor-results-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
risk_information2 = RiskInformation2.new(
  processor_results: ProcessorResults1.new(
    risk_score: 'riskScore4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

