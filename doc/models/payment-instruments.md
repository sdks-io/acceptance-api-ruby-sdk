
# Payment Instruments

*This model accepts additional fields of type Object.*

## Structure

`PaymentInstruments`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Customers Payment Instruments. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_instruments = PaymentInstruments.new(
  href: '/tms/v2/customers/D9F340DD3DB9C276E053A2598D0A41A3/payment-instruments',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

