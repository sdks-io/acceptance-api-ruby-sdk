
# Delete Customer Shipping Address Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerShippingAddressException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error8]`](../../doc/models/error-8.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerShippingAddressException51Exception => e
  puts "Caught DeleteCustomerShippingAddressException51Exception: #{e.message}"
end
```

