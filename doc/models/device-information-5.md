
# Device Information 5

*This model accepts additional fields of type Object.*

## Structure

`DeviceInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `http_accept_browser_value` | `String` | Optional | Value of the Accept header sent by the customer’s web browser.<br>**Note** If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `ip_address` | `String` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `user_agent_browser_value` | `String` | Optional | Value of the User-Agent header sent by the customer’s web browser.<br>Note If the customer’s browser provides a value, you must include it in your request.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
device_information5 = DeviceInformation5.new(
  http_accept_browser_value: 'httpAcceptBrowserValue8',
  ip_address: 'ipAddress8',
  user_agent_browser_value: 'userAgentBrowserValue4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

