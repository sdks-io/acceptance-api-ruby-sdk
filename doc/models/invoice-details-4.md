
# Invoice Details 4

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `purchase_order_number` | `String` | Optional | Value used by your customer to identify the order. This value is typically a purchase order number. Visa Acceptance<br>recommends that you do not populate the field with all zeros or nines.<br><br>**Constraints**: *Maximum Length*: `50` |
| `purchase_order_date` | `String` | Optional | Date the order was processed. `Format: YYYY-MM-DD`.<br><br>**Constraints**: *Maximum Length*: `10` |
| `purchase_contact_name` | `String` | Optional | The name of the individual or the company contacted for company authorized purchases.<br><br>**Constraints**: *Maximum Length*: `36` |
| `taxable` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether an order is taxable. This value must be true if the sum of all _lineItems[].taxAmount_ values > 0.<br><br>If you do not include any `lineItems[].taxAmount` values in your request, Visa Acceptance does not include<br>`invoiceDetails.taxable` in the data it sends to the processor.<br><br>Possible values:<br><br>- **true**<br>- **false** |
| `vat_invoice_reference_number` | `String` | Optional | VAT invoice number associated with the transaction.<br><br>**Constraints**: *Maximum Length*: `15` |
| `commodity_code` | `String` | Optional | International description code of the overall order’s goods or services or the Categorizes purchases for VAT<br>reporting. Contact your acquirer for a list of codes.<br><br>**Constraints**: *Maximum Length*: `4` |
| `transaction_advice_addendum` | [`Array[TransactionAdviceAddendum]`](../../doc/models/transaction-advice-addendum.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details4 = InvoiceDetails4.new(
  purchase_order_number: 'purchaseOrderNumber8',
  purchase_order_date: 'purchaseOrderDate4',
  purchase_contact_name: 'purchaseContactName4',
  taxable: false,
  vat_invoice_reference_number: 'vatInvoiceReferenceNumber6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

