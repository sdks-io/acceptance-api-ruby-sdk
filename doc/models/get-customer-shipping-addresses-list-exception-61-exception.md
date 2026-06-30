
# Get Customer Shipping Addresses List Exception 61 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerShippingAddressesListException61Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error4]`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerShippingAddressesListException61Exception => e
  puts "Caught GetCustomerShippingAddressesListException61Exception: #{e.message}"
end
```

