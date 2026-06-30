
# Patch Instrument Identifier Exception 21 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchInstrumentIdentifierException21Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error1]`](../../doc/models/error-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchInstrumentIdentifierException21Exception => e
  puts "Caught PatchInstrumentIdentifierException21Exception: #{e.message}"
end
```

