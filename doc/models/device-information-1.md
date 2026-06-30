
# Device Information 1

*This model accepts additional fields of type Object.*

## Structure

`DeviceInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `host_name` | `String` | Optional | DNS resolved hostname from `ipAddress`.<br><br>**Constraints**: *Maximum Length*: `60` |
| `ip_address` | `String` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `user_agent` | `String` | Optional | Customer’s browser as identified from the HTTP header data. For example, `Mozilla` is the value that identifies<br>the Netscape browser.<br><br>**Constraints**: *Maximum Length*: `40` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
device_information1 = DeviceInformation1.new(
  host_name: 'hostName4',
  ip_address: 'ipAddress0',
  user_agent: 'userAgent6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

