
# Invoice Details 3

*This model accepts additional fields of type Object.*

## Structure

`InvoiceDetails3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `product_id` | `String` | Optional | Product identifier code. Also known as the Stock Keeping Unit (SKU) code for the product.<br><br>**Constraints**: *Maximum Length*: `35` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_details3 = InvoiceDetails3.new(
  product_id: 'productId2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

