
# Create Order Request

*This model accepts additional fields of type Object.*

## Structure

`CreateOrderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation39`](../../doc/models/client-reference-information-39.md) | Optional | - |
| `processing_information` | [`ProcessingInformation25`](../../doc/models/processing-information-25.md) | Optional | - |
| `merchant_information` | [`MerchantInformation16`](../../doc/models/merchant-information-16.md) | Optional | - |
| `payment_information` | [`PaymentInformation26`](../../doc/models/payment-information-26.md) | Optional | - |
| `order_information` | [`OrderInformation30`](../../doc/models/order-information-30.md) | Optional | - |
| `sender_information` | [`SenderInformation2`](../../doc/models/sender-information-2.md) | Optional | - |
| `event_information` | [`EventInformation`](../../doc/models/event-information.md) | Optional | - |
| `travel_information` | [`TravelInformation8`](../../doc/models/travel-information-8.md) | Optional | - |
| `recipient_information` | [`RecipientInformation2`](../../doc/models/recipient-information-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
create_order_request = CreateOrderRequest.new(
  client_reference_information: ClientReferenceInformation39.new(
    reconciliation_id: 'reconciliationId2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation25.new(
    processing_instruction: 'processingInstruction8',
    authorization_options: AuthorizationOptions5.new(
      auth_type: 'authType2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    action_list: [
      'actionList3',
      'actionList4'
    ],
    high_risk_transaction_flag: 'highRiskTransactionFlag2',
    transaction_retry: 'transactionRetry8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  merchant_information: MerchantInformation16.new(
    merchant_descriptor: MerchantDescriptor11.new(
      name: 'name2',
      email: 'email4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    cancel_url: 'cancelUrl8',
    success_url: 'successUrl6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation26.new(
    payment_type: PaymentType19.new(
      name: 'name6',
      method: Method19.new(
        name: 'name6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    tokenized_payment_method: TokenizedPaymentMethod2.new(
      description: 'description0',
      usage_pattern: 'usagePattern8',
      usage_type: 'usageType0',
      allow_multiple_tokens: false,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    industry_type: 'industryType6',
    e_wallet: EWallet13.new(
      account_id: 'accountId4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation30.new(
    amount_details: AmountDetails32.new(
      total_amount: 'totalAmount4',
      currency: 'currency0',
      discount_amount: 'discountAmount2',
      shipping_amount: 'shippingAmount6',
      shipping_discount_amount: 'shippingDiscountAmount0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    bill_to: BillTo14.new(
      email: 'email8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ship_to: ShipTo11.new(
      first_name: 'firstName0',
      last_name: 'lastName8',
      address1: 'address12',
      address2: 'address26',
      locality: 'locality4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    line_items: [
      LineItem9.new(
        product_name: 'productName8',
        product_description: 'productDescription0',
        product_sku: 'productSku8',
        quantity: 132,
        type_of_supply: 'typeOfSupply8',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    invoice_details: InvoiceDetails14.new(
      product_description: 'productDescription6',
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

