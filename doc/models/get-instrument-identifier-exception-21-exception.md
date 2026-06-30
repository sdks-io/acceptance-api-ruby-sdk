
# Get Instrument Identifier Exception 21 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetInstrumentIdentifierException21Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error1]`](../../doc/models/error-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetInstrumentIdentifierException21Exception => e
  puts "Caught GetInstrumentIdentifierException21Exception: #{e.message}"
end
```

