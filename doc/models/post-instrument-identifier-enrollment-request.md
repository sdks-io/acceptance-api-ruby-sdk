
# Post Instrument Identifier Enrollment Request

*This model accepts additional fields of type Object.*

## Structure

`PostInstrumentIdentifierEnrollmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `links` | [`Links21`](../../doc/models/links-21.md) | Optional, Read-only | - |
| `id` | `String` | Optional | The Id of the Instrument Identifier Token. |
| `object` | `String` | Optional, Read-only | The type.<br><br>Possible Values:<br><br>- instrumentIdentifier |
| `state` | `String` | Optional, Read-only | Issuers state for the card number.<br>Possible Values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `type` | `String` | Optional | The type of Instrument Identifier.<br>Possible Values:<br><br>- enrollable card<br>- enrollable token |
| `token_provisioning_information` | [`TokenProvisioningInformation`](../../doc/models/token-provisioning-information.md) | Optional | - |
| `card` | [`Card2`](../../doc/models/card-2.md) | Optional | - |
| `bank_account` | [`BankAccount1`](../../doc/models/bank-account-1.md) | Optional | - |
| `tokenized_card` | [`Tmsv2TokenizedCard`](../../doc/models/tmsv-2-tokenized-card.md) | Optional | - |
| `issuer` | [`Issuer4`](../../doc/models/issuer-4.md) | Optional, Read-only | - |
| `processing_information` | [`ProcessingInformation28`](../../doc/models/processing-information-28.md) | Optional | - |
| `bill_to` | [`BillTo3`](../../doc/models/bill-to-3.md) | Optional | - |
| `metadata` | [`Metadata3`](../../doc/models/metadata-3.md) | Optional, Read-only | - |
| `embedded` | [`Embedded2`](../../doc/models/embedded-2.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
post_instrument_identifier_enrollment_request = PostInstrumentIdentifierEnrollmentRequest.new(
  links: Links21.new(
    mself: Self20.new(
      href: 'href0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    payment_instruments: PaymentInstruments1.new(
      href: 'href0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  id: 'id0',
  object: 'instrumentIdentifier',
  state: 'ACTIVE',
  type: 'type0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

