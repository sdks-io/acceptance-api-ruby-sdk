
# Buyer Information 9

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date_of_birth` | `String` | Optional | Recipient’s date of birth. **Format**: `YYYYMMDD`.<br><br>This field is a `pass-through`, which means that Visa Acceptance ensures that the value is eight numeric characters<br>but otherwise does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, Visa Acceptance does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `8` |
| `gender` | `String` | Optional | Customer's gender. Possible values are F (female), M (male),O (other).<br><br>**Constraints**: *Maximum Length*: `3` |
| `language` | `String` | Optional | language setting of the user.<br>Supports 2-character language codes (e.g., en, fr) and 5-character locale values (e.g., en-US, fr-CA).<br><br>**Constraints**: *Maximum Length*: `5` |
| `note_to_seller` | `String` | Optional | Note to the recipient of the funds in this transaction<br><br>**Constraints**: *Maximum Length*: `255` |
| `personal_identification` | [`Array[PersonalIdentification2]`](../../doc/models/personal-identification-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information9 = BuyerInformation9.new(
  date_of_birth: 'dateOfBirth0',
  gender: 'gender8',
  language: 'language0',
  note_to_seller: 'noteToSeller2',
  personal_identification: [
    PersonalIdentification2.new(
      id: 'id8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PersonalIdentification2.new(
      id: 'id8',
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

