
# Invoice Details 13

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `barcode_number` | `String` | Optional | Barcode ID scanned from the Payment Application.<br><br>**Constraints**: *Maximum Length*: `100` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details13 = InvoiceDetails13.new(
  barcode_number: 'barcodeNumber2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

