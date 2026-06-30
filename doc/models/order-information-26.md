
# Order Information 26

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bill_to` | [`BillTo12`](../../doc/models/bill-to-12.md) | Optional | - |
| `ship_to` | [`ShipTo9`](../../doc/models/ship-to-9.md) | Optional | - |
| `amount_details` | [`AmountDetails28`](../../doc/models/amount-details-28.md) | Optional | - |
| `line_items` | [`Array[LineItem7]`](../../doc/models/line-item-7.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails12`](../../doc/models/invoice-details-12.md) | Optional | - |
| `shipping_details` | [`ShippingDetails5`](../../doc/models/shipping-details-5.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information26 = OrderInformation26.new(
  bill_to: BillTo12.new(
    name: 'name8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo9.new(
    email: 'email2',
    title: 'title0',
    first_name: 'firstName0',
    middle_name: 'middleName2',
    last_name: 'lastName8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  amount_details: AmountDetails28.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    discount_amount: 'discountAmount2',
    tax_amount: 'taxAmount8',
    duty_amount: 'dutyAmount2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  line_items: [
    LineItem7.new(
      product_sku: 'productSku8',
      product_name: 'productName8',
      quantity: 132,
      unit_price: 'unitPrice8',
      discount_amount: 'discountAmount4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  invoice_details: InvoiceDetails12.new(
    cost_center: 'costCenter6',
    product_description: 'productDescription6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

