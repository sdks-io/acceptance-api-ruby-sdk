
# Get Customer Shipping Address Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerShippingAddressException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerShippingAddressException1Exception => e
  puts "Caught GetCustomerShippingAddressException1Exception: #{e.message}"
end
```

