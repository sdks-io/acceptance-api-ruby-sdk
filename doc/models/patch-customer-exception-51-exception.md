
# Patch Customer Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchCustomerException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error15]`](../../doc/models/error-15.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchCustomerException51Exception => e
  puts "Caught PatchCustomerException51Exception: #{e.message}"
end
```

