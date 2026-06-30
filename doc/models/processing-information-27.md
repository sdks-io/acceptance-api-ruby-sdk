
# Processing Information 27

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation27`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_list` | `Array[String]` | Optional | Array of actions (one or more) to be included in the payment to invoke bundled services.<br>Possible values are one or more of follows:<br><br>- `TOKEN_RETRIEVE`: Use this when Alternative Payment token retrieval is requested.<br>- `TOKEN_DELETE`: Use this when Alternative Payment token deletion is requested. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information27 = ProcessingInformation27.new(
  action_list: [
    'actionList7'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

