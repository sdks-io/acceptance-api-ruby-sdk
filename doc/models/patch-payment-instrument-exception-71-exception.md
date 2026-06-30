
# Patch Payment Instrument Exception 71 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchPaymentInstrumentException71Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error4]`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchPaymentInstrumentException71Exception => e
  puts "Caught PatchPaymentInstrumentException71Exception: #{e.message}"
end
```

