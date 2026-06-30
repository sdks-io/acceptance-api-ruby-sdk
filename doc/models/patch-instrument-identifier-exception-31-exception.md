
# Patch Instrument Identifier Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchInstrumentIdentifierException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchInstrumentIdentifierException31Exception => e
  puts "Caught PatchInstrumentIdentifierException31Exception: #{e.message}"
end
```

