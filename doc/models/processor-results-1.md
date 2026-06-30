
# Processor Results 1

*This model accepts additional fields of type Object.*

## Structure

`ProcessorResults1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `risk_score` | `String` | Optional | Risk score returned by the processor. Possible<br>values of 0-10. A value of 10 indicates a high risk.<br><br>**Constraints**: *Maximum Length*: `25` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processor_results1 = ProcessorResults1.new(
  risk_score: 'riskScore8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

