
# Delete Payment Instrument Exception 21 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeletePaymentInstrumentException21Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeletePaymentInstrumentException21Exception => e
  puts "Caught DeletePaymentInstrumentException21Exception: #{e.message}"
end
```

