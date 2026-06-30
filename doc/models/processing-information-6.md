
# Processing Information 6

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `enhanced_data_enabled` | `TrueClass \| FalseClass` | Optional | The possible values for the reply field are:<br><br>- `true` : the airline data was included in the request to the processor.<br>- `false` : the airline data was not included in the request to the processor.<br><br>Returned by authorization, capture, or credit services. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information6 = ProcessingInformation6.new(
  enhanced_data_enabled: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

