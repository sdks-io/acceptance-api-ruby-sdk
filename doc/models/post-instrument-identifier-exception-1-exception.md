
# Post Instrument Identifier Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostInstrumentIdentifierException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostInstrumentIdentifierException1Exception => e
  puts "Caught PostInstrumentIdentifierException1Exception: #{e.message}"
end
```

