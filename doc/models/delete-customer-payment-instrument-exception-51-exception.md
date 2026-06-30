
# Delete Customer Payment Instrument Exception 51 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerPaymentInstrumentException51Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error8]`](../../doc/models/error-8.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerPaymentInstrumentException51Exception => e
  puts "Caught DeleteCustomerPaymentInstrumentException51Exception: #{e.message}"
end
```

