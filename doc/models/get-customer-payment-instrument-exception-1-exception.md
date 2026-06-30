
# Get Customer Payment Instrument Exception 1 Exception

*This model accepts additional fields of type Object.*

## Structure

`GetCustomerPaymentInstrumentException1Exception`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errors` | [`Array[Error]`](../../doc/models/error.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
begin
  # make the API call
rescue GetCustomerPaymentInstrumentException1Exception => e
  puts "Caught GetCustomerPaymentInstrumentException1Exception: #{e.message}"
end
```

