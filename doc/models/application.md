
# Application

*This model accepts additional fields of type Object.*

## Structure

`Application`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | The name of the Visa Acceptance transaction type (such as CC settlement or CC authorization) that the merchant wants to process in a transaction request. More than one transaction type can included in a transaction request. Each transaction type separately returns their own status, reasonCode, rCode, and rFlag messages. |
| `status` | `String` | Optional | The description for this field is not available. |
| `reason_code` | `String` | Optional | 3-digit reason code that indicates why the customer profile payment succeeded or failed. |
| `r_code` | `String` | Optional | Indicates whether the service request was successful.<br>Possible values:<br><br>- `-1`: An error occurred.<br>- `0`: The request was declined.<br>- `1`: The request was successful. |
| `r_flag` | `String` | Optional | One-word description of the result of the application. |
| `reconciliation_id` | `String` | Optional | Reference number that you use to reconcile your Visa Acceptance reports with your processor reports. |
| `r_message` | `String` | Optional | Message that explains the reply flag for the application. |
| `return_code` | `Integer` | Optional | The description for this field is not available. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
application = Application.new(
  name: 'name4',
  status: 'status6',
  reason_code: 'reasonCode8',
  r_code: 'rCode8',
  r_flag: 'rFlag8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

