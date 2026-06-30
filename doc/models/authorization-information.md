
# Authorization Information

*This model accepts additional fields of type Object.*

## Structure

`AuthorizationInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `approval_code` | `String` | Optional | The authorization code returned by the processor.<br><br>**Constraints**: *Maximum Length*: `6` |
| `reason_code` | `String` | Optional | Reply flag for the original transaction.<br><br>**Constraints**: *Maximum Length*: `50` |
| `reversal_submitted` | `String` | Optional | Flag indicating whether a full authorization reversal was successfully submitted.<br><br>Possible values:<br><br>- Y: The authorization reversal was successfully submitted.<br>- N: The authorization reversal was not successfully submitted. You must send a credit request for a refund.<br><br>This field is supported only for **FDC Nashville Global**.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
authorization_information = AuthorizationInformation.new(
  approval_code: 'approvalCode4',
  reason_code: 'reasonCode8',
  reversal_submitted: 'reversalSubmitted2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

