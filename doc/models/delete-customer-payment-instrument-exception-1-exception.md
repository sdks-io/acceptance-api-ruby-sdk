
# Delete Customer Payment Instrument Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerPaymentInstrumentException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue DeleteCustomerPaymentInstrumentException1Exception => e
  puts "Caught DeleteCustomerPaymentInstrumentException1Exception: #{e.message}"
end
```

