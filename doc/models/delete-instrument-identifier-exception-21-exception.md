
# Delete Instrument Identifier Exception 21 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteInstrumentIdentifierException21Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteInstrumentIdentifierException21Exception => e
  puts "Caught DeleteInstrumentIdentifierException21Exception: #{e.message}"
end
```

