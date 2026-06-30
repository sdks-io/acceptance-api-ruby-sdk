
# Patch Customers Payment Instrument Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`PatchCustomersPaymentInstrumentException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error15]`](../../doc/models/error-15.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PatchCustomersPaymentInstrumentException51Exception => e
  puts "Caught PatchCustomersPaymentInstrumentException51Exception: #{e.message}"
end
```

