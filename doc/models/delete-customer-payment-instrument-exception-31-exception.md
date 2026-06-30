
# Delete Customer Payment Instrument Exception 31 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerPaymentInstrumentException31Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error3]`](../../doc/models/error-3.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerPaymentInstrumentException31Exception => e
  puts "Caught DeleteCustomerPaymentInstrumentException31Exception: #{e.message}"
end
```

