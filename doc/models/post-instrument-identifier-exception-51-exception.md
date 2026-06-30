
# Post Instrument Identifier Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostInstrumentIdentifierException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error4]`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostInstrumentIdentifierException51Exception => e
  puts "Caught PostInstrumentIdentifierException51Exception: #{e.message}"
end
```

