
# Update Order Request

*This model accepts additional fields of type Object.*

## Structure

`UpdateOrderRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `client_reference_information` | [`ClientReferenceInformation39`](../../doc/models/client-reference-information-39.md) | Optional | - |
| `order_information` | [`OrderInformation31`](../../doc/models/order-information-31.md) | Optional | - |
| `merchant_information` | [`MerchantInformation17`](../../doc/models/merchant-information-17.md) | Optional | - |
| `payment_information` | [`PaymentInformation28`](../../doc/models/payment-information-28.md) | Optional | - |
| `processing_information` | [`ProcessingInformation26`](../../doc/models/processing-information-26.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
update_order_request = UpdateOrderRequest.new(
  client_reference_information: ClientReferenceInformation39.new(
    reconciliation_id: 'reconciliationId2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  order_information: OrderInformation31.new(
    amount_details: AmountDetails32.new(
      total_amount: '102.21',
      currency: 'USD',
      discount_amount: 'discountAmount2',
      shipping_amount: 'shippingAmount6',
      shipping_discount_amount: 'shippingDiscountAmount0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    ship_to: ShipTo11.new(
      first_name: 'RTS',
      last_name: 'VDP',
      address1: '201 S. Division St.',
      address2: 'address26',
      locality: 'Ann Arbor',
      administrative_area: 'MI',
      postal_code: '48104-2201',
      country: 'US',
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
      'invoiceDescription' => JSON.parse('{"productDescription":"Description of the product invoice"}')
    }
  ),
  merchant_information: MerchantInformation17.new(
    merchant_descriptor: MerchantDescriptor11.new(
      name: 'Merchant1',
      email: 'merchant1@gmail.com',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_information: PaymentInformation28.new(
    payment_type: PaymentType19.new(
      name: 'ewallet',
      method: Method19.new(
        name: 'payPal',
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
  processing_information: ProcessingInformation26.new(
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

