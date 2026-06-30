
# Order Information 31

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation31`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails32`](../../doc/models/amount-details-32.md) | Optional | - |
| `ship_to` | [`ShipTo11`](../../doc/models/ship-to-11.md) | Optional | - |
| `line_items` | [`Array[LineItem9]`](../../doc/models/line-item-9.md) | Optional | **Constraints**: *Maximum Items*: `10` |
| `invoice_details` | [`InvoiceDetails14`](../../doc/models/invoice-details-14.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information31 = OrderInformation31.new(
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
    ),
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
)
```

