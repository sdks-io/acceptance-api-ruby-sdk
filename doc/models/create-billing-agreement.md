
# Create Billing Agreement

*This model accepts additional fields of type Object.*

## Structure

`CreateBillingAgreement`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agreement_information` | [`AgreementInformation6`](../../doc/models/agreement-information-6.md) | Optional | - |
| `client_reference_information` | [`ClientReferenceInformation28`](../../doc/models/client-reference-information-28.md) | Optional | - |
| `aggregator_information` | [`AggregatorInformation5`](../../doc/models/aggregator-information-5.md) | Optional | - |
| `consumer_authentication_information` | [`ConsumerAuthenticationInformation2`](../../doc/models/consumer-authentication-information-2.md) | Optional | - |
| `device_information` | [`DeviceInformation5`](../../doc/models/device-information-5.md) | Optional | - |
| `installment_information` | [`InstallmentInformation4`](../../doc/models/installment-information-4.md) | Optional | - |
| `merchant_information` | [`MerchantInformation11`](../../doc/models/merchant-information-11.md) | Optional | - |
| `order_information` | [`OrderInformation20`](../../doc/models/order-information-20.md) | Optional | - |
| `payment_information` | [`PaymentInformation16`](../../doc/models/payment-information-16.md) | Optional | - |
| `processing_information` | [`ProcessingInformation19`](../../doc/models/processing-information-19.md) | Optional | - |
| `buyer_information` | [`BuyerInformation6`](../../doc/models/buyer-information-6.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
create_billing_agreement = CreateBillingAgreement.new(
  agreement_information: AgreementInformation6.new(
    id: 'id2',
    date_signed: 'dateSigned2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  client_reference_information: ClientReferenceInformation28.new(
    code: 'code4',
    reconciliation_id: 'reconciliationId2',
    paused_request_id: 'pausedRequestId2',
    transaction_id: 'transactionId6',
    comments: 'comments2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  aggregator_information: AggregatorInformation5.new(
    name: 'name0',
    sub_merchant: SubMerchant.new(
      card_acceptor_id: 'cardAcceptorId0',
      id: 'id6',
      name: 'name6',
      address1: 'address16',
      locality: 'locality4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  consumer_authentication_information: ConsumerAuthenticationInformation2.new(
    authentication_transaction_context_id: 'authenticationTransactionContextId4',
    cavv: 'cavv2',
    transaction_token: 'transactionToken0',
    xid: 'xid4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  device_information: DeviceInformation5.new(
    http_accept_browser_value: 'httpAcceptBrowserValue6',
    ip_address: 'ipAddress6',
    user_agent_browser_value: 'userAgentBrowserValue6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

