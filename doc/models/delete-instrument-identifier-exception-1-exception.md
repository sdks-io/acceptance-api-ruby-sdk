
# Delete Instrument Identifier Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteInstrumentIdentifierException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error1]`](../../doc/models/error-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteInstrumentIdentifierException1Exception => e
  puts "Caught DeleteInstrumentIdentifierException1Exception: #{e.message}"
end
```

