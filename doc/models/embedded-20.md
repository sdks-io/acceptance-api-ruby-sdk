
# Embedded 20

Payment Instrument Resources.

*This model accepts additional fields of type Object.*

## Structure

`Embedded20`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_instruments` | [`Array[PaymentInstruments12]`](../../doc/models/payment-instruments-12.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded20 = Embedded20.new(
  payment_instruments: [
    PaymentInstruments12.new(
      links: Links20.new(
        mself: Self19.new(
          href: 'href0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        customer: Self18.new(
          href: 'href2',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      id: 'id8',
      object: 'object4',
      default: false,
      state: 'state6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PaymentInstruments12.new(
      links: Links20.new(
        mself: Self19.new(
          href: 'href0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        customer: Self18.new(
          href: 'href2',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      id: 'id8',
      object: 'object4',
      default: false,
      state: 'state6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PaymentInstruments12.new(
      links: Links20.new(
        mself: Self19.new(
          href: 'href0',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        customer: Self18.new(
          href: 'href2',
          additional_properties: {
            'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
          }
        ),
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      id: 'id8',
      object: 'object4',
      default: false,
      state: 'state6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    )
  ],
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

