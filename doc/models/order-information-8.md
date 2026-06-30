
# Order Information 8

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails9`](../../doc/models/amount-details-9.md) | Optional | - |
| `bill_to` | [`BillTo2`](../../doc/models/bill-to-2.md) | Optional | - |
| `ship_to` | [`ShipTo2`](../../doc/models/ship-to-2.md) | Optional | - |
| `line_items` | [`Array[LineItem4]`](../../doc/models/line-item-4.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails4`](../../doc/models/invoice-details-4.md) | Optional | - |
| `shipping_details` | [`ShippingDetails1`](../../doc/models/shipping-details-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information8 = OrderInformation8.new(
  amount_details: AmountDetails9.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    discount_amount: 'discountAmount2',
    duty_amount: 'dutyAmount2',
    gratuity_amount: 'gratuityAmount4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bill_to: BillTo2.new(
    title: 'title4',
    first_name: 'firstName4',
    middle_name: 'middleName6',
    last_name: 'lastName2',
    company: Company.new(
      name: 'name0',
      address1: 'address18',
      address2: 'address22',
      locality: 'locality0',
      administrative_area: 'administrativeArea6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  ship_to: ShipTo2.new(
    administrative_area: 'administrativeArea0',
    country: 'country8',
    postal_code: 'postalCode6',
    email: 'email2',
    county: 'county8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  line_items: [
    LineItem4.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    LineItem4.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    LineItem4.new(
      product_code: 'productCode4',
      product_name: 'productName8',
      product_sku: 'productSku8',
      quantity: 132,
      unit_price: 'unitPrice8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  invoice_details: InvoiceDetails4.new(
    purchase_order_number: 'purchaseOrderNumber8',
    purchase_order_date: 'purchaseOrderDate4',
    purchase_contact_name: 'purchaseContactName4',
    taxable: false,
    vat_invoice_reference_number: 'vatInvoiceReferenceNumber4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

