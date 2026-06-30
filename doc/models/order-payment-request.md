
# Order Payment Request

*This model accepts additional fields of type Object.*

## Structure

`OrderPaymentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation3`](../../doc/models/client-reference-information-3.md) | Optional | - |
| `processing_information` | [`ProcessingInformation21`](../../doc/models/processing-information-21.md) | Optional | - |
| `payment_information` | [`PaymentInformation20`](../../doc/models/payment-information-20.md) | Optional | - |
| `order_information` | [`OrderInformation24`](../../doc/models/order-information-24.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_payment_request = OrderPaymentRequest.new(
  client_reference_information: ClientReferenceInformation3.new(
    code: 'code4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  processing_information: ProcessingInformation21.new(
    action_list: [
      'actionList3',
      'actionList4'
    ],
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation20.new(
    payment_type: PaymentType1.new(
      method: Method1.new(
        name: 'name6',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    e_wallet: EWallet7.new(
      account_id: 'accountId4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation24.new(
    amount_details: AmountDetails26.new(
      total_amount: 'totalAmount4',
      currency: 'currency0',
      sub_total_amount: 'subTotalAmount0',
      handling_amount: 'handlingAmount2',
      shipping_amount: 'shippingAmount6',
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

