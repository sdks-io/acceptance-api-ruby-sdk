
# Invoice Details 14

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails14`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `product_description` | `String` | Optional | Brief description of item. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details14 = InvoiceDetails14.new(
  product_description: 'productDescription2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

