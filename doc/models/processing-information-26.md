
# Processing Information 26

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_list` | `Array[String]` | Optional | Array of actions (one or more) to be included in the void to invoke bundled services along with void.<br>Possible values:<br><br>- `AP_UPDATE_ORDER`: Use this when Alternative Payment Update order service is requested.<br>- `AP_EXTEND_ORDER`: Use this when Alternative Payment extend order service is requested. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information26 = ProcessingInformation26.new(
  action_list: [
    'actionList9'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

