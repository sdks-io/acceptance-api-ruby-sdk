
# Application Information

*This model accepts additional fields of type Object.*

## Structure

`ApplicationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `status` | `String` | Optional | The status of the submitted transaction. |
| `reason_code` | `String` | Optional | Indicates the reason why a request succeeded or failed and possible action to take if a request fails.<br><br>For details, see the appendix of reason codes in the documentation for the relevant payment method. |
| `r_code` | `String` | Optional | Indicates whether the service request was successful.<br>Possible values:<br><br>- `-1`: An error occurred.<br>- `0`: The request was declined.<br>- `1`: The request was successful. |
| `r_flag` | `String` | Optional | One-word description of the result of the application. |
| `applications` | [`Array[Application]`](../../doc/models/application.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
application_information = ApplicationInformation.new(
  status: 'status8',
  reason_code: 'reasonCode0',
  r_code: 'rCode0',
  r_flag: 'rFlag0',
  applications: [
    Application.new(
      name: 'name8',
      status: 'status0',
      reason_code: 'reasonCode8',
      r_code: 'rCode8',
      r_flag: 'rFlag8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

