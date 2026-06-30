
# Patch Customers Payment Instrument Exception 71 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchCustomersPaymentInstrumentException71Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error4]`](../../doc/models/error-4.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchCustomersPaymentInstrumentException71Exception => e
  puts "Caught PatchCustomersPaymentInstrumentException71Exception: #{e.message}"
end
```

