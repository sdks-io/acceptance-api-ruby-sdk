
# Delete Instrument Identifier Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteInstrumentIdentifierException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error2]`](../../doc/models/error-2.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteInstrumentIdentifierException31Exception => e
  puts "Caught DeleteInstrumentIdentifierException31Exception: #{e.message}"
end
```

