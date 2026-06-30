
# Post Tokenized Card Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostTokenizedCardException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostTokenizedCardException41Exception => e
  puts "Caught PostTokenizedCardException41Exception: #{e.message}"
end
```

