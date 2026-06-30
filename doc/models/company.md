
# Company

*This model accepts additional fields of type Object.*

## Structure

`Company`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of the customer’s company.<br><br>**Visa Acceptance through VisaNet**<br>Credit card networks cannot process transactions that contain non-ASCII characters. Visa Acceptance through VisaNet accepts and stores non-ASCII characters correctly and displays them correctly in reports. However, the limitations of the credit card networks prevent Visa Acceptance through VisaNet from transmitting non-ASCII characters to the credit card networks. Therefore, Visa Acceptance through VisaNet replaces non-ASCII characters with meaningless ASCII characters for transmission to the credit card networks.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line in the street address of the company purchasing the product.<br><br>**Constraints**: *Maximum Length*: `40` |
| `address_2` | `String` | Optional | Additional address information for the company purchasing the product.<br><br>**Constraints**: *Maximum Length*: `40` |
| `locality` | `String` | Optional | City in the address of the company purchasing the product.<br><br>**Constraints**: *Maximum Length*: `30` |
| `administrative_area` | `String` | Optional | State or province in the address of the company purchasing the product. Use the State, Province, and Territory<br>Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | Postal code in the address of the company purchasing the product. The postal code must consist of 5 to 9 digits.<br><br>When the company country is the U.S., the 9-digit postal code must follow this format:<br>**[5 digits][dash][4 digits]**<br><br>#### Example<br><br>`12345-6789`<br><br>When the company country is Canada, the 6-digit postal code must follow this format:<br>**[alpha][numeric][alpha][space][numeric][alpha][numeric]**<br><br>#### Example<br><br>`A1B 2C3`<br><br>**Constraints**: *Maximum Length*: `10` |
| `country` | `String` | Optional | Country in the address of the company purchasing the product. Use the [ISO Standard Country Codes](<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
company = Company.new(
  name: 'name0',
  address1: 'address18',
  address2: 'address22',
  locality: 'locality0',
  administrative_area: 'administrativeArea6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

