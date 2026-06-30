
# Invoice Details

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_number` | `String` | Optional | Invoice Number. |
| `barcode_number` | `String` | Optional | Barcode Number. |
| `expiration_date` | `String` | Optional | Expiration Date. |
| `purchase_order_number` | `String` | Optional | Value used by your customer to identify the order. This value is typically a purchase order number. Visa Acceptance<br>recommends that you do not populate the field with all zeros or nines.<br><br>**Constraints**: *Maximum Length*: `50` |
| `purchase_order_date` | `String` | Optional | Date the order was processed. `Format: YYYY-MM-DD`.<br><br>**Constraints**: *Maximum Length*: `10` |
| `purchase_contact_name` | `String` | Optional | The name of the individual or the company contacted for company authorized purchases.<br><br>**Constraints**: *Maximum Length*: `36` |
| `taxable` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether an order is taxable. This value must be true if the sum of all _lineItems[].taxAmount_ values > 0.<br><br>If you do not include any `lineItems[].taxAmount` values in your request, Visa Acceptance does not include<br>`invoiceDetails.taxable` in the data it sends to the processor.<br><br>Possible values:<br><br>- **true**<br>- **false** |
| `vat_invoice_reference_number` | `String` | Optional | VAT invoice number associated with the transaction.<br><br>**Constraints**: *Maximum Length*: `15` |
| `commodity_code` | `String` | Optional | International description code of the overall order’s goods or services or the Categorizes purchases for VAT<br>reporting. Contact your acquirer for a list of codes.<br><br>**Constraints**: *Maximum Length*: `4` |
| `merchandise_code` | `Integer` | Optional | Identifier for the merchandise. This field is supported only on the processors listed in this field description.<br><br>#### American Express Direct<br><br>Possible value:<br><br>- 1000: Gift card<br><br>#### Visa Acceptance through VisaNet<br><br>This value must be right justified. In Japan, this value is called a _goods code_.<br><br>#### JCN Gateway<br><br>This value must be right justified. In Japan, this value is called a _goods code_. |
| `transaction_advice_addendum` | [`Array[TransactionAdviceAddendum]`](../../doc/models/transaction-advice-addendum.md) | Optional | - |
| `reference_data_code` | `String` | Optional | Code that identifies the value of the `referenceDataNumber` field.<br><br>This field is a pass-through, which means that Visa Acceptance does not verify the value or modify it in any way<br>before sending it to the processor.<br><br>**Constraints**: *Maximum Length*: `3` |
| `reference_data_number` | `String` | Optional | Reference number. The meaning of this value is identified by the value of the `referenceDataCode` field.<br><br>This field is a pass-through, which means that Visa Acceptance does not verify the value or modify it in any way<br>before sending it to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `sales_slip_number` | `Integer` | Optional | Transaction identifier that is generated. You have the option of printing the sales slip number on the receipt.<br>This field is supported only on Visa Acceptance through Visanet and JCN gateway.<br><br>Optional field.<br><br>#### Card Present processing message<br><br>If you included this field in the request, the returned value is the value that you sent in the request.<br>If you did not include this field in the request, the system generated this value for you.<br><br>The difference between this reply field and the `processorInformation.systemTraceAuditNumber` field is that the<br>system generates the system trace audit number (STAN), and you must print the receipt number on the receipt;<br>whereas you can generate the sales slip number, and you can choose to print the sales slip number on the receipt.<br><br>**Constraints**: `<= 99999` |
| `invoice_date` | `String` | Optional | Date of the tax calculation. Use format YYYYMMDD. You can provide a date in the past if you are calculating tax for a refund and want to know what the tax was on the date the order was placed.<br>You can provide a date in the future if you are calculating the tax for a future date, such as an upcoming tax holiday.<br><br>The default is the date, in Pacific time, that the bank receives the request.<br>Keep this in mind if you are in a different time zone and want the tax calculated with the rates that are applicable on a specific date.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br><br>**Constraints**: *Maximum Length*: `8` |
| `cost_center` | `String` | Optional | Cost centre of the merchant<br><br>**Constraints**: *Maximum Length*: `25` |
| `issuer_message` | `String` | Optional | Text message from the issuer. If you give the customer a receipt, display this value on the receipt.<br><br>**Constraints**: *Maximum Length*: `41` |
| `product_description` | `String` | Optional | Brief description of item. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details = InvoiceDetails.new(
  invoice_number: 'invoiceNumber4',
  barcode_number: 'barcodeNumber4',
  expiration_date: 'expirationDate8',
  purchase_order_number: 'purchaseOrderNumber4',
  purchase_order_date: 'purchaseOrderDate0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

