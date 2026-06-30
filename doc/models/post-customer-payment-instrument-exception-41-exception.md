
# Post Customer Payment Instrument Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`PostCustomerPaymentInstrumentException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue PostCustomerPaymentInstrumentException41Exception => e
  puts "Caught PostCustomerPaymentInstrumentException41Exception: #{e.message}"
end
```

