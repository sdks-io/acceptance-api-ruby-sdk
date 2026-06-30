
# Processing Information 21

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_list` | `Array[String]` | Optional | Array of actions (one or more) to be included in the order to invoke bundled services along with order.<br>Possible values:<br><br>- `AP_ORDER`: Use this when Alternative Payment Order service is requested. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information21 = ProcessingInformation21.new(
  action_list: [
    'actionList1',
    'actionList2'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

