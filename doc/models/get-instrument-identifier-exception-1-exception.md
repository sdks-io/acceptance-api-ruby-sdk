
# Get Instrument Identifier Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetInstrumentIdentifierException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetInstrumentIdentifierException1Exception => e
  puts "Caught GetInstrumentIdentifierException1Exception: #{e.message}"
end
```

