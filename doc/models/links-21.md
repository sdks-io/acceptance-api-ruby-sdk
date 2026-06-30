
# Links 21

*This model accepts additional fields of type Object.*

## Structure

`Links21`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `mself` | [`Self20`](../../doc/models/self-20.md) | Optional, Read-only | - |
| `payment_instruments` | [`PaymentInstruments1`](../../doc/models/payment-instruments-1.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
links21 = Links21.new(
  mself: Self20.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_instruments: PaymentInstruments1.new(
    href: 'href0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

