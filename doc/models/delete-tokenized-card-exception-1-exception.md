
# Delete Tokenized Card Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteTokenizedCardException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error1]`](../../doc/models/error-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteTokenizedCardException1Exception => e
  puts "Caught DeleteTokenizedCardException1Exception: #{e.message}"
end
```

