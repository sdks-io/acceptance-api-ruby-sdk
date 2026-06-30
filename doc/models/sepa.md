
# Sepa

*This model accepts additional fields of type Object.*

## Structure

`Sepa`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `direct_debit_sepa` | [`DirectDebitSepa`](../../doc/models/direct-debit-sepa.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
sepa = Sepa.new(
  direct_debit_sepa: DirectDebitSepa.new(
    reference: 'reference4',
    signature_date: 'signatureDate4',
    url: 'url4',
    type: 'type0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

