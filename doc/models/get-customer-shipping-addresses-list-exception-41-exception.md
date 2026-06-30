
# Get Customer Shipping Addresses List Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerShippingAddressesListException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error8]`](../../doc/models/error-8.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerShippingAddressesListException41Exception => e
  puts "Caught GetCustomerShippingAddressesListException41Exception: #{e.message}"
end
```

