
# Electronic Verification Results 1

*This model accepts additional fields of type Object.*

## Structure

`ElectronicVerificationResults1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `email` | `String` | Optional | Mapped Electronic Verification response code for the customer’s email address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `email_raw` | `String` | Optional | Raw Electronic Verification response code from the processor for the customer’s email address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `name` | `String` | Optional | #### Visa Platform Connect<br><br>Mapped Electronic Verification response code for the customer’s name.<br><br>Valid values :<br><br>'Y'   Yes, the data Matches<br>'N'   No Match<br>'O'   Partial Match<br><br>**Constraints**: *Maximum Length*: `30` |
| `name_raw` | `String` | Optional | #### Visa Platform Connect<br><br>Raw Electronic Verification response code from the processor for the customer’s name.<br><br>Valid values :<br><br>'01'     Match<br>'50'     Partial Match<br>'99'     No Match<br><br>**Constraints**: *Maximum Length*: `30` |
| `phone_number` | `String` | Optional | Mapped Electronic Verification response code for the customer’s phone number.<br><br>**Constraints**: *Maximum Length*: `1` |
| `phone_number_raw` | `String` | Optional | Raw Electronic Verification response code from the processor for the customer’s phone number.<br><br>**Constraints**: *Maximum Length*: `1` |
| `street` | `String` | Optional | Mapped Electronic Verification response code for the customer’s street address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `street_raw` | `String` | Optional | Raw Electronic Verification response code from the processor for the customer’s street address.<br><br>**Constraints**: *Maximum Length*: `1` |
| `postal_code` | `String` | Optional | Mapped Electronic Verification response code for the customer’s postal code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `postal_code_raw` | `String` | Optional | Raw Electronic Verification response code from the processor for the customer’s postal code.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
electronic_verification_results1 = ElectronicVerificationResults1.new(
  email: 'email0',
  email_raw: 'emailRaw4',
  name: 'name6',
  name_raw: 'nameRaw6',
  phone_number: 'phoneNumber6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

