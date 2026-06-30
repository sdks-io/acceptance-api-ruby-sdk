
# Processor Information

Processor Information

*This model accepts additional fields of type Object.*

## Structure

`ProcessorInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `pre_approval_token` | `String` | Optional | Token received in original session service.<br><br>**Constraints**: *Maximum Length*: `60` |
| `authorization_options` | [`AuthorizationOptions1`](../../doc/models/authorization-options-1.md) | Optional | - |
| `reversal` | [`Reversal`](../../doc/models/reversal.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processor_information = ProcessorInformation.new(
  pre_approval_token: 'preApprovalToken0',
  authorization_options: AuthorizationOptions1.new(
    pan_return_indicator: 'panReturnIndicator8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  reversal: Reversal.new(
    pre_approval_token: 'preApprovalToken0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

