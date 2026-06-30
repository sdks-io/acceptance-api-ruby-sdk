
# Invoice

*This model accepts additional fields of type Object.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `number` | `String` | Optional | Invoice Number. |
| `barcode_number` | `String` | Optional | Barcode Number. |
| `expiration_date` | `String` | Optional | Expiration Date. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice = Invoice.new(
  number: 'number6',
  barcode_number: 'barcodeNumber4',
  expiration_date: 'expirationDate0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

