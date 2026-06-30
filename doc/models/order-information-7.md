
# Order Information 7

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails10`](../../doc/models/amount-details-10.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails5`](../../doc/models/invoice-details-5.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information7 = OrderInformation7.new(
  amount_details: AmountDetails10.new(
    total_amount: 'totalAmount4',
    currency: 'currency0',
    processor_transaction_fee: 'processorTransactionFee0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  invoice_details: InvoiceDetails5.new(
    level3_transmission_status: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

