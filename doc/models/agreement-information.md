
# Agreement Information

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agreement_id` | `String` | Optional | Identifier for the mandate being signed for. This mandate id is required for all the subsequent transactions. |
| `id` | `String` | Optional | The processor specific billing agreement ID. References an approved recurring payment for goods or services. This value is sent by merchant via Visa Acceptance to processor. The value sent in this field is procured by the merchant from the processor.<br><br>**Constraints**: *Maximum Length*: `128` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information = AgreementInformation.new(
  agreement_id: 'agreementId6',
  id: 'id4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

