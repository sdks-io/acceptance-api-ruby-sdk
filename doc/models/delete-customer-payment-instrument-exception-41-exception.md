
# Delete Customer Payment Instrument Exception 41 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerPaymentInstrumentException41Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error2]`](../../doc/models/error-2.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerPaymentInstrumentException41Exception => e
  puts "Caught DeleteCustomerPaymentInstrumentException41Exception: #{e.message}"
end
```

