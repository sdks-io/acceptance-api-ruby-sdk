
# Invoice Details 12

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cost_center` | `String` | Optional | Cost centre of the merchant. |
| `product_description` | `String` | Optional | Brief description of item. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details12 = InvoiceDetails12.new(
  cost_center: 'costCenter4',
  product_description: 'productDescription4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

