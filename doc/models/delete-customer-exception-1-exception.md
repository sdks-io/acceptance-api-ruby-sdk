
# Delete Customer Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerException1Exception => e
  puts "Caught DeleteCustomerException1Exception: #{e.message}"
end
```

