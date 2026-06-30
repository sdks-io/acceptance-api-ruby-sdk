
# Client Reference Information 47

*This model accepts additional fields of type Object.*

## Structure

`ClientReferenceInformation47`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | Merchant-generated order reference or tracking number. It is recommended that you send a unique value for each<br>transaction so that you can perform meaningful searches for the transaction.<br><br>#### Used by<br><br>**Authorization**<br>Required field.<br><br>#### PIN Debit<br><br>Requests for PIN debit reversals need to use the same merchant reference number that was used in the transaction that is being<br>reversed.<br><br>Required field for all PIN Debit requests (purchase, credit, and reversal).<br><br>#### FDC Nashville Global<br><br>Certain circumstances can cause the processor to truncate this value to 15 or 17 characters for Level II and Level III processing, which can cause a discrepancy between the value you submit and the value included in some processor reports.<br><br>**Constraints**: *Maximum Length*: `50` |
| `application_version` | `String` | Optional | Version of the Visa Acceptance application or integration used for a transaction. |
| `application_name` | `String` | Optional | The name of the Connection Method client (such as Virtual Terminal or SOAP Toolkit API) that the merchant uses to send a transaction request to Visa Acceptance. |
| `application_user` | `String` | Optional | The entity that is responsible for running the transaction and submitting the processing request to Visa Acceptance. This could be a person, a system, or a connection method. |
| `partner` | [`Partner16`](../../doc/models/partner-16.md) | Optional | - |
| `comments` | `String` | Optional | Brief description of the order or any comment you wish to add to the order.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
client_reference_information47 = ClientReferenceInformation47.new(
  code: 'code2',
  application_version: 'applicationVersion4',
  application_name: 'applicationName6',
  application_user: 'applicationUser6',
  partner: Partner16.new(
    solution_id: 'solutionId2',
    third_party_certification_number: 'thirdPartyCertificationNumber6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

