
# Payment Instruments 1

*This model accepts additional fields of type Object.*

## Structure

`PaymentInstruments1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `href` | `String` | Optional, Read-only | Link to the Instrument Identifiers Payment Instruments. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_instruments1 = PaymentInstruments1.new(
  href: 'tms/v1/instrumentidentifiers/7010000000016241111/paymentinstruments',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

