
# Partner 2

*This model accepts additional fields of type Object.*

## Structure

`Partner2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `developer_id` | `String` | Optional | Identifier for the developer that helped integrate a partner solution to Visa Acceptance.<br><br>Send this value in all requests that are sent through the partner solutions built by that developer.<br>Visa Acceptance assigns the ID to the developer.<br><br>**Note** When you see a developer ID of 999 in reports, the developer ID that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `solution_id` | `String` | Optional | Identifier for the partner that is integrated to Visa Acceptance.<br><br>Send this value in all requests that are sent through the partner solution. Visa Acceptance assigns the ID to the partner.<br><br>**Note** When you see a solutionId of 999 in reports, the solutionId that was submitted is incorrect.<br><br>**Constraints**: *Maximum Length*: `8` |
| `third_party_certification_number` | `String` | Optional | Value that identifies the application vendor and application version for a third party gateway.<br>Visa Acceptance provides you with this value during testing and validation.<br>This field is supported only on Visa Acceptance through VisaNet.<br><br>#### Used by<br><br>**Authorization, Authorization Reversal, Capture, Credit, Incremental Authorization, and Void**<br>Optional field.<br><br>#### PIN debit<br><br>Required field for PIN debit credit, PIN debit purchase, or PIN debit reversal request.<br><br>**Constraints**: *Maximum Length*: `12` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
partner2 = Partner2.new(
  developer_id: 'developerId0',
  solution_id: 'solutionId8',
  third_party_certification_number: 'thirdPartyCertificationNumber6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

