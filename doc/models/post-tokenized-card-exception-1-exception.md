
# Post Tokenized Card Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostTokenizedCardException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostTokenizedCardException1Exception => e
  puts "Caught PostTokenizedCardException1Exception: #{e.message}"
end
```

