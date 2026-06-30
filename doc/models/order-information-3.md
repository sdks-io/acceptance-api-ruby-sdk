
# Order Information 3

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails2`](../../doc/models/amount-details-2.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails3`](../../doc/models/invoice-details-3.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information3 = OrderInformation3.new(
  amount_details: AmountDetails2.new(
    total_amount: 'totalAmount4',
    authorized_amount: 'authorizedAmount0',
    currency: 'currency0',
    settlement_amount: 'settlementAmount0',
    settlement_currency: 'settlementCurrency8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  invoice_details: InvoiceDetails3.new(
    product_id: 'productId2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

