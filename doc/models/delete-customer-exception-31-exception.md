
# Delete Customer Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerException31Exception => e
  puts "Caught DeleteCustomerException31Exception: #{e.message}"
end
```

