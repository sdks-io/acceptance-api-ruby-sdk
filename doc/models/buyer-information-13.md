
# Buyer Information 13

*This model accepts additional fields of type Object.*

## Structure

`BuyerInformation13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `company_tax_id` | `String` | Optional | Company’s tax identifier. This is only used for eCheck service.<br><br>**Constraints**: *Maximum Length*: `9` |
| `currency` | `String` | Optional | Currency used for the order. Use the three-character I[ISO Standard Currency Codes.](<br><br>For an authorization reversal (`reversalInformation`) or a capture (`processingOptions.capture` is set to `true`), you must use the same currency that you used in your payment authorization request.<br><br>#### DCC for First Data<br><br>Your local currency. For details, see the `currency` field description in [Dynamic Currency Conversion For First Data Using the SCMP API](<br><br># For details about currency as used in partial authorizations, see "Features for Debit Cards and Prepaid Cards" in the [Credit Card Services Using the SCMP API Guide](<br><br>**Constraints**: *Maximum Length*: `3` |
| `date_of_birth` | `Date` | Optional | Date of birth of the customer. Format: YYYY-MM-DD |
| `personal_identification` | [`Array[PersonalIdentification9]`](../../doc/models/personal-identification-9.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
buyer_information13 = BuyerInformation13.new(
  company_tax_id: 'companyTaxID6',
  currency: 'currency8',
  date_of_birth: Date.iso8601('1960-12-30'),
  personal_identification: [
    PersonalIdentification9.new(
      id: 'id8',
      type: 'type2',
      issued_by: IssuedBy.new(
        administrative_area: 'administrativeArea4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    PersonalIdentification9.new(
      id: 'id8',
      type: 'type2',
      issued_by: IssuedBy.new(
        administrative_area: 'administrativeArea4',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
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

