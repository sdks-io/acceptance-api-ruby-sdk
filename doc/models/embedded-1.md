
# Embedded 1

Additional resources for the Payment Instrument.

*This model accepts additional fields of type Object.*

## Structure

`Embedded1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `instrument_identifier` | [`TmsEmbeddedInstrumentIdentifier`](../../doc/models/tms-embedded-instrument-identifier.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded1 = Embedded1.new(
  instrument_identifier: TmsEmbeddedInstrumentIdentifier.new(
    links: Links21.new(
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
    ),
    id: 'id4',
    object: 'object2',
    state: 'state0',
    type: 'type6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

