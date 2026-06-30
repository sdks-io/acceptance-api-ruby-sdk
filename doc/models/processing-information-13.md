
# Processing Information 13

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_list` | `Array[String]` | Optional | Array of actions (one or more) to be included in the void to invoke bundled services along with void.<br>Possible values:<br><br>- `AP_CANCEL`: Use this when Alternative Payment Void service is requested. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information13 = ProcessingInformation13.new(
  action_list: [
    'actionList7'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

