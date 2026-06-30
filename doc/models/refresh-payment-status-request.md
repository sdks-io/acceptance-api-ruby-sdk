
# Refresh Payment Status Request

*This model accepts additional fields of type Object.*

## Structure

`RefreshPaymentStatusRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_information` | [`PaymentInformation14`](../../doc/models/payment-information-14.md) | Optional | - |
| `client_reference_information` | [`ClientReferenceInformation26`](../../doc/models/client-reference-information-26.md) | Optional | - |
| `agreement_information` | [`AgreementInformation5`](../../doc/models/agreement-information-5.md) | Optional | - |
| `processing_information` | [`ProcessingInformation18`](../../doc/models/processing-information-18.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
refresh_payment_status_request = RefreshPaymentStatusRequest.new(
  payment_information: PaymentInformation14.new(
    customer: Customer10.new(
      customer_id: 'customerId4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    payment_type: PaymentType11.new(
      name: 'name6',
      method: Method2.new(
        name: 'name6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  client_reference_information: ClientReferenceInformation26.new(
    code: 'code4',
    reconciliation_id: 'reconciliationId2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  agreement_information: AgreementInformation5.new(
    agreement_id: 'agreementId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation18.new(
    action_list: [
      'actionList3',
      'actionList4'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

