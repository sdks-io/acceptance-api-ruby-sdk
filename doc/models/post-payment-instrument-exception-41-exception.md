
# Post Payment Instrument Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostPaymentInstrumentException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostPaymentInstrumentException41Exception => e
  puts "Caught PostPaymentInstrumentException41Exception: #{e.message}"
end
```

