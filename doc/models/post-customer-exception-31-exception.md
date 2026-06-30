
# Post Customer Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostCustomerException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error2]`](../../doc/models/error-2.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostCustomerException31Exception => e
  puts "Caught PostCustomerException31Exception: #{e.message}"
end
```

