
# Direct Debit Sepa

*This model accepts additional fields of type Object.*

## Structure

`DirectDebitSepa`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reference` | `String` | Optional | Mandate reference as returned on the first transaction in the<br>sequence<br><br>**Constraints**: *Maximum Length*: `255` |
| `signature_date` | `String` | Optional | Date of the initial transaction, format is YYYY-MM-DD. Date<br>can be taken from the finaltimestamp of the SUCCEEDED<br>notification for the first transaction in the sequence.<br><br>**Constraints**: *Maximum Length*: `255` |
| `url` | `String` | Optional | Valid URL pointing to the SEPA mandate, needs to be accessible<br>by our risk and compliance department.<br><br>**Constraints**: *Maximum Length*: `255` |
| `type` | `String` | Optional | Sequence type of the direct debit, defaults to “oneOff”. Valid<br>values:<br>oneOff The direct debit is executed once.<br>first First direct debit in a series of recurring ones.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
direct_debit_sepa = DirectDebitSepa.new(
  reference: 'reference0',
  signature_date: 'signatureDate2',
  url: 'url8',
  type: 'type6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

