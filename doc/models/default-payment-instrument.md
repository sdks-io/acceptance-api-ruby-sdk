
# Default Payment Instrument

*This model accepts additional fields of type Object.*

## Structure

`DefaultPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The Id of the Customers default Payment Instrument |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
default_payment_instrument = DefaultPaymentInstrument.new(
  id: 'id6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

