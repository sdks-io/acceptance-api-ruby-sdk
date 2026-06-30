
# Get Customer Shipping Addresses List Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerShippingAddressesListException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerShippingAddressesListException31Exception => e
  puts "Caught GetCustomerShippingAddressesListException31Exception: #{e.message}"
end
```

