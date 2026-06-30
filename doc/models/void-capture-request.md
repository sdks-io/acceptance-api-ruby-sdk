
# Void Capture Request

*This model accepts additional fields of type Object.*

## Structure

`VoidCaptureRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation4`](../../doc/models/client-reference-information-4.md) | Optional | - |
| `payment_information` | [`PaymentInformation9`](../../doc/models/payment-information-9.md) | Optional | - |
| `order_information` | [`OrderInformation14`](../../doc/models/order-information-14.md) | Optional | - |
| `agreement_information` | [`AgreementInformation1`](../../doc/models/agreement-information-1.md) | Optional | - |
| `merchant_information` | [`MerchantInformation7`](../../doc/models/merchant-information-7.md) | Optional | - |
| `processing_information` | [`ProcessingInformation13`](../../doc/models/processing-information-13.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
void_capture_request = VoidCaptureRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    code: 'code4',
    paused_request_id: 'pausedRequestId2',
    comments: 'comments2',
    partner: Partner2.new(
      developer_id: 'developerId0',
      solution_id: 'solutionId2',
      third_party_certification_number: 'thirdPartyCertificationNumber6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    application_name: 'applicationName2',
    transaction_id: '',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation9.new(
    payment_type: PaymentType3.new(
      name: 'name6',
      sub_type_name: 'subTypeName0',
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
  order_information: OrderInformation14.new(
    amount_details: AmountDetails5.new(
      total_amount: 'totalAmount4',
      currency: 'currency0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  agreement_information: AgreementInformation1.new(
    agreement_id: 'agreementId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  merchant_information: MerchantInformation7.new(
    transaction_local_date_time: 'transactionLocalDateTime4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

