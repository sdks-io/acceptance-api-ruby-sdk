
# Device Information 9

*This model accepts additional fields of type Object.*

## Structure

`DeviceInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ip_address` | `String` | Optional | IP address of the customer.<br><br>#### Used by<br><br>**Authorization, Capture, and Credit**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `45` |
| `host_name` | `String` | Optional | DNS resolved hostname from `ipAddress`.<br><br>**Constraints**: *Maximum Length*: `60` |
| `cookies_accepted` | `String` | Optional | Whether the customer’s browser accepts cookies. This field can contain one of the following values:<br><br>- `yes`: The customer’s browser accepts cookies.<br>- `no`: The customer’s browser does not accept cookies. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
device_information9 = DeviceInformation9.new(
  ip_address: 'ipAddress6',
  host_name: 'hostName8',
  cookies_accepted: 'cookiesAccepted6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

