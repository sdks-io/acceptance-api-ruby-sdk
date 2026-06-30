
# Issuer Information 30

*This model accepts additional fields of type Object.*

## Structure

`IssuerInformation30`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | This field contains the issuer name.<br><br>**Constraints**: *Maximum Length*: `200` |
| `country` | `String` | Optional | This field contains [2-character ISO Country Codes]( for the issuer.<br><br>**Constraints**: *Maximum Length*: `2` |
| `bin_length` | `String` | Optional | This field contains the length of the BIN.<br><br>**Constraints**: *Maximum Length*: `2` |
| `phone_number` | `String` | Optional | This field contains the customer service phone number for the issuer.<br><br>**Constraints**: *Maximum Length*: `50` |
| `transaction_information` | `String` | Optional | In a Mastercard Transaction, this field contains the unique identifier (Transaction Link ID) for the first transaction in a transaction life cycle.<br>This ID is crucial for maintaining continuity and linking subsequent operations to the original transaction.<br><br>**Constraints**: *Maximum Length*: `36` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer_information30 = IssuerInformation30.new(
  name: 'name8',
  country: 'country2',
  bin_length: 'binLength8',
  phone_number: 'phoneNumber8',
  transaction_information: 'transactionInformation6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

