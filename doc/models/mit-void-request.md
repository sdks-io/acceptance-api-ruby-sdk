
# Mit Void Request

*This model accepts additional fields of type Object.*

## Structure

`MitVoidRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation`](../../doc/models/client-reference-information.md) | Optional | - |
| `payment_information` | [`PaymentInformation9`](../../doc/models/payment-information-9.md) | Optional | - |
| `order_information` | [`OrderInformation14`](../../doc/models/order-information-14.md) | Optional | - |
| `processing_information` | [`ProcessingInformation17`](../../doc/models/processing-information-17.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
mit_void_request = MitVoidRequest.new(
  client_reference_information: ClientReferenceInformation.new(
    code: 'code4',
    reconciliation_id: 'reconciliationId2',
    paused_request_id: 'pausedRequestId2',
    transaction_id: '',
    comments: 'comments2',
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
  processing_information: ProcessingInformation17.new(
    payment_id: 'paymentId4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

