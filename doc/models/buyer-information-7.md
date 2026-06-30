
# Buyer Information 7

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation7`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `date_of_birth` | `String` | Optional | Recipient’s date of birth. **Format**: `YYYYMMDD`.<br><br>This field is a `pass-through`, which means that Visa Acceptance ensures that the value is eight numeric characters<br>but otherwise does not verify the value or modify it in any way before sending it to the processor. If the field<br>is not required for the transaction, Visa Acceptance does not forward it to the processor.<br><br>**Constraints**: *Maximum Length*: `8` |
| `gender` | `String` | Optional | Customer's gender. Possible values are F (female), M (male), O (other).<br><br>**Constraints**: *Maximum Length*: `1` |
| `language` | `String` | Optional | language setting of the user<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information7 = BuyerInformation7.new(
  date_of_birth: 'dateOfBirth2',
  gender: 'gender6',
  language: 'language2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

