
# Order Information 9

*This model accepts additional fields of type Object.*

## Structure

`OrderInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_details` | [`AmountDetails12`](../../doc/models/amount-details-12.md) | Optional | - |
| `invoice_details` | [`InvoiceDetails5`](../../doc/models/invoice-details-5.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
order_information9 = OrderInformation9.new(
  amount_details: AmountDetails12.new(
    settlement_amount: 'settlementAmount0',
    settlement_currency: 'settlementCurrency8',
    exchange_rate: 'exchangeRate6',
    foreign_amount: 'foreignAmount8',
    foreign_currency: 'foreignCurrency2',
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

