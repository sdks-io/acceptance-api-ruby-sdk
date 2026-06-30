
# Order Information 33

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation33`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bill_to` | [`BillTo56`](../../doc/models/bill-to-56.md) | Optional | - |
| `ship_to` | [`ShipTo25`](../../doc/models/ship-to-25.md) | Optional | - |
| `line_items` | [`Array[LineItem11]`](../../doc/models/line-item-11.md) | Optional | Transaction Line Item data. |
| `amount_details` | [`AmountDetails35`](../../doc/models/amount-details-35.md) | Optional | - |
| `shipping_details` | [`ShippingDetails8`](../../doc/models/shipping-details-8.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails16`](../../doc/models/invoice-details-16.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information33 = OrderInformation33.new(
  bill_to: BillTo56.new(
    first_name: 'firstName4',
    last_name: 'lastName2',
    middle_name: 'middleName6',
    name_suffix: 'nameSuffix8',
    address1: 'address16',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo25.new(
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
    LineItem11.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      tax_amount: 'taxAmount6',
      quantity: 132,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    LineItem11.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      tax_amount: 'taxAmount6',
      quantity: 132,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    LineItem11.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      tax_amount: 'taxAmount6',
      quantity: 132,
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  amount_details: AmountDetails35.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    tax_amount: 'taxAmount8',
    authorized_amount: 'authorizedAmount0',
    settlement_amount: 'settlementAmount0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  shipping_details: ShippingDetails8.new(
    gift_wrap: false,
    shipping_method: 'shippingMethod6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

