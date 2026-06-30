
# Get Customer Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerException1Exception => e
  puts "Caught GetCustomerException1Exception: #{e.message}"
end
```

