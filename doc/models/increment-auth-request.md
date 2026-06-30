
# Increment Auth Request

*This model accepts additional fields of type Object.*

## Structure

`IncrementAuthRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation2`](../../doc/models/client-reference-information-2.md) | Optional | - |
| `processing_information` | [`ProcessingInformation2`](../../doc/models/processing-information-2.md) | Optional | - |
| `order_information` | [`OrderInformation2`](../../doc/models/order-information-2.md) | Optional | - |
| `merchant_information` | [`MerchantInformation2`](../../doc/models/merchant-information-2.md) | Optional | - |
| `travel_information` | [`TravelInformation1`](../../doc/models/travel-information-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
increment_auth_request = IncrementAuthRequest.new(
  client_reference_information: ClientReferenceInformation2.new(
    code: 'TC50171_3',
    partner: Partner1.new(
      original_transaction_id: 'originalTransactionId0',
      developer_id: 'developerId0',
      solution_id: 'solutionId2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    application_name: 'applicationName2',
    application_version: 'applicationVersion6',
    application_user: 'applicationUser8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation2.new(
    authorization_options: AuthorizationOptions3.new(
      initiator: Initiator1.new(
        stored_credential_used: true,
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
  order_information: OrderInformation2.new(
    amount_details: AmountDetails3.new(
      additional_amount: '22.49',
      currency: 'USD',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  merchant_information: MerchantInformation2.new(
    transaction_local_date_time: '20191002080000',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  travel_information: TravelInformation1.new(
    duration: '4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

