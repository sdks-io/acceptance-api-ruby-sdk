
# Delete Payment Instrument Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeletePaymentInstrumentException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error8]`](../../doc/models/error-8.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeletePaymentInstrumentException31Exception => e
  puts "Caught DeletePaymentInstrumentException31Exception: #{e.message}"
end
```

