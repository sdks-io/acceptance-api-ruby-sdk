
# Issuer Information 6

*This model accepts additional fields of type Object.*

## Structure

`IssuerInformation6`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | This field contains the issuer name.<br><br>**Constraints**: *Maximum Length*: `200` |
| `country` | `String` | Optional | This field contains [2-character ISO Country Codes]( for the issuer.<br><br>**Constraints**: *Maximum Length*: `2` |
| `bin_length` | `String` | Optional | This field contains the length of the BIN. In some cases, this field may be absent if we do not receive accurate information from the network source.<br><br>**Constraints**: *Maximum Length*: `2` |
| `account_prefix` | `String` | Optional | This field contains the first 6 to 8 digits of a primary account number (PAN). The length of the field is determined by [PCI-DSS standards for truncation]( case the input is not the full intrument (PAN or TOKEN), this field may be truncated.<br><br>**Constraints**: *Maximum Length*: `8` |
| `phone_number` | `String` | Optional | This field contains the customer service phone number for the issuer.<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer_information6 = IssuerInformation6.new(
  name: 'name6',
  country: 'country0',
  bin_length: 'binLength6',
  account_prefix: 'accountPrefix8',
  phone_number: 'phoneNumber4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

