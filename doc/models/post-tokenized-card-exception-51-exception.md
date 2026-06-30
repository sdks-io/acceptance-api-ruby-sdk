
# Post Tokenized Card Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostTokenizedCardException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error4]`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostTokenizedCardException51Exception => e
  puts "Caught PostTokenizedCardException51Exception: #{e.message}"
end
```

