
# Post Customer Shipping Address Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostCustomerShippingAddressException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostCustomerShippingAddressException41Exception => e
  puts "Caught PostCustomerShippingAddressException41Exception: #{e.message}"
end
```

