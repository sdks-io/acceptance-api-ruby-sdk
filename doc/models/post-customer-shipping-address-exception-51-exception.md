
# Post Customer Shipping Address Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostCustomerShippingAddressException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error4]`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostCustomerShippingAddressException51Exception => e
  puts "Caught PostCustomerShippingAddressException51Exception: #{e.message}"
end
```

