
# Processing Information 23

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation23`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `session_type` | `String` | Optional | Will have 2 values, 'U' (Update) , 'N' (New). Any other values will be rejected. Default will be 'N'<br><br>**Constraints**: *Maximum Length*: `5` |
| `payment_flow_mode` | `String` | Optional | Whether merchant wants to pass the flow Inline or want to invoke Klarna Hosted Page<br><br>**Constraints**: *Maximum Length*: `50` |
| `action_list` | `Array[String]` | Optional | Possible values are one or more of follows:<br><br>- `AP_SESSIONS`: Use this when Alternative Payment Sessions service is requested. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information23 = ProcessingInformation23.new(
  session_type: 'sessionType6',
  payment_flow_mode: 'paymentFlowMode0',
  action_list: [
    'actionList7',
    'actionList8',
    'actionList9'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

