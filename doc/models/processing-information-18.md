
# Processing Information 18

*This model accepts additional fields of type Object.*

## Structure

`ProcessingInformation18`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_list` | `Array[String]` | Optional | Array of actions (one or more) to be included in the payment to invoke bundled services along with payment status.<br><br>Possible values are one or more of follows:<br><br>- `AP_STATUS`: Use this when Alternative Payment check status service is requested.<br><br>- `AP_SESSION_STATUS`: Use this when Alternative Payment check status service for Paypal, Klarna is requested.<br><br>- `AP_INITIATE_STATUS`: Use this when Alternative Payment check status service for KCP is requested.<br><br>- `AP_ORDER_STATUS`: Use this when Alternative Payment check status service for order status request.<br><br>- `AP_AUTH_STATUS`: Use this when Alternative Payment check status service for auth status request.<br><br>- `AP_CAPTURE_STATUS`: Use this when Alternative Payment check status service for capture status request.<br><br>- `AP_REFUND_STATUS`: Use this when Alternative Payment check status service for refund status request. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
processing_information18 = ProcessingInformation18.new(
  action_list: [
    'actionList3',
    'actionList4'
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

