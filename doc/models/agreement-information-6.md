
# Agreement Information 6

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Identifier for the mandate.<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `50` |
| `date_signed` | `String` | Optional | Date the mandate has been signed.  Format YYYYMMdd<br><br>#### SEPA/BACS<br><br>Required for Import Mandate<br><br>**Constraints**: *Maximum Length*: `8` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information6 = AgreementInformation6.new(
  id: 'id0',
  date_signed: 'dateSigned0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

