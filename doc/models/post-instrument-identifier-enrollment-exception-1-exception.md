
# Post Instrument Identifier Enrollment Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostInstrumentIdentifierEnrollmentException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostInstrumentIdentifierEnrollmentException1Exception => e
  puts "Caught PostInstrumentIdentifierEnrollmentException1Exception: #{e.message}"
end
```

