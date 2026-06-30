
# Get Customer Shipping Addresses List Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerShippingAddressesListException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerShippingAddressesListException1Exception => e
  puts "Caught GetCustomerShippingAddressesListException1Exception: #{e.message}"
end
```

