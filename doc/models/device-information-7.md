
# Device Information 7

*This model accepts additional fields of type Object.*

## Structure

`DeviceInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip_address` | `String` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `device_type` | `String` | Optional | The device type at the client side.<br><br>**Constraints**: *Maximum Length*: `60` |
| `id` | `String` | Optional | ../../../commons/definitions/device.yaml#/properties/id<br><br>**Constraints**: *Maximum Length*: `50` |
| `user_agent` | `String` | Optional | Customer’s browser as identified from the HTTP header data. For example, `Mozilla` is the value that identifies<br>the Netscape browser.<br><br>**Constraints**: *Maximum Length*: `40` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
device_information7 = DeviceInformation7.new(
  ip_address: 'ipAddress2',
  device_type: 'deviceType6',
  id: 'id2',
  user_agent: 'userAgent8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

