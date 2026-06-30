
# Patch Customers Shipping Address Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchCustomersShippingAddressException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchCustomersShippingAddressException1Exception => e
  puts "Caught PatchCustomersShippingAddressException1Exception: #{e.message}"
end
```

