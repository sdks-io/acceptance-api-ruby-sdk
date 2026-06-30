
# Delete Tokenized Card Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteTokenizedCardException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error8]`](../../doc/models/error-8.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteTokenizedCardException41Exception => e
  puts "Caught DeleteTokenizedCardException41Exception: #{e.message}"
end
```

