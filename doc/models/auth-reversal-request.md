
# Auth Reversal Request

*This model accepts additional fields of type Object.*

## Structure

`AuthReversalRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation4`](../../doc/models/client-reference-information-4.md) | Optional | - |
| `reversal_information` | [`ReversalInformation`](../../doc/models/reversal-information.md) | Optional | - |
| `processing_information` | [`ProcessingInformation3`](../../doc/models/processing-information-3.md) | Optional | - |
| `order_information` | [`OrderInformation4`](../../doc/models/order-information-4.md) | Optional | - |
| `point_of_sale_information` | [`PointOfSaleInformation2`](../../doc/models/point-of-sale-information-2.md) | Optional | - |
| `payment_information` | [`PaymentInformation3`](../../doc/models/payment-information-3.md) | Optional | - |
| `processor_information` | [`ProcessorInformation3`](../../doc/models/processor-information-3.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
auth_reversal_request = AuthReversalRequest.new(
  client_reference_information: ClientReferenceInformation4.new(
    code: 'TC50171_3',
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
    transaction_id: 'code',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  reversal_information: ReversalInformation.new(
    amount_details: AmountDetails5.new(
      total_amount: '102.21',
      currency: 'currency0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    reason: 'testing',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation3.new(
    payment_solution: 'paymentSolution6',
    reconciliation_id: 'reconciliationId4',
    link_id: 'linkId8',
    report_group: 'reportGroup4',
    visa_checkout_id: 'visaCheckoutId6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation4.new(
    amount_details: AmountDetails6.new(
      service_fee_amount: 'serviceFeeAmount2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    line_items: [
      LineItem1.new(
        quantity: 132,
        unit_price: 'unitPrice8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  point_of_sale_information: PointOfSaleInformation2.new(
    emv: Emv2.new(
      tags: 'tags4',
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
)
```

