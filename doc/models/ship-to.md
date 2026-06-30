
# Ship To

*This model accepts additional fields of type Object.*

## Structure

`ShipTo`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `String` | Optional | The title of the person receiving the product.<br><br>**Constraints**: *Maximum Length*: `10` |
| `first_name` | `String` | Optional | First name of the recipient.<br><br>#### Litle<br><br>Maximum length: 25<br><br>#### All other processors<br><br>Maximum length: 60<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `middle_name` | `String` | Optional | Middle name of the recipient.<br><br>#### Litle<br><br>Maximum length: 25<br><br>#### All other processors<br><br>Maximum length: 60<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `last_name` | `String` | Optional | Last name of the recipient.<br><br>#### Litle<br><br>Maximum length: 25<br><br>#### All other processors<br><br>Maximum length: 60<br><br>Optional field.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_1` | `String` | Optional | First line of the shipping address.<br><br>Required field for authorization if any shipping address information is included in the request; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `60` |
| `address_2` | `String` | Optional | Second line of the shipping address.<br><br>Optional field.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `60` |
| `locality` | `String` | Optional | City of the shipping address.<br><br>Required field for authorization if any shipping address information is included in the request and shipping to the U.S. or<br>Canada; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `50` |
| `administrative_area` | `String` | Optional | State or province of the shipping address. Use the [State, Province, and Territory Codes for the United States and Canada]( (maximum length: 2)<br><br>Required field for authorization if any shipping address information is included in the request and shipping to the U.S.<br>or Canada; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `50` |
| `postal_code` | `String` | Optional | Postal code for the shipping address. The postal code must consist of 5 to 9 digits.<br><br>Required field for authorization if any shipping address information is included in the request and<br>shipping to the U.S. or Canada; otherwise, optional.<br><br>When the billing country is the U.S., the 9-digit postal code must follow this format:<br>[5 digits][dash][4 digits]<br><br>Example 12345-6789<br><br>When the billing country is Canada, the 6-digit postal code must follow this format:<br>[alpha][numeric][alpha][space][numeric][alpha][numeric]<br><br>Example A1B 2C3<br><br>#### American Express Direct<br><br>Before sending the postal code to the processor, all nonalphanumeric characters are removed and, if the<br>remaining value is longer than nine characters, the value is truncated starting from the right side.<br><br>#### Tax Calculation<br><br>Optional field for U.S. and Canadian taxes. Not applicable to international and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `32` |
| `county` | `String` | Optional | U.S. county if available.<br><br>**Constraints**: *Maximum Length*: `50` |
| `country` | `String` | Optional | Country of the shipping address. Use the two-character [ISO Standard Country Codes.](<br><br>Required field for authorization if any shipping address information is included in the request; otherwise, optional.<br><br>#### Tax Calculation<br><br>Optional field for U.S., Canadian, international tax, and value added taxes.<br>Billing address objects will be used to determine the cardholder’s location when shipTo objects are not present.<br><br>**Constraints**: *Maximum Length*: `2` |
| `district` | `String` | Optional | Neighborhood, community, or region within a city or municipality.<br><br>**Constraints**: *Maximum Length*: `50` |
| `building_number` | `String` | Optional | Building number in the street address. For example, the building number is 187 in the following address:<br><br>Rua da Quitanda 187<br><br>**Constraints**: *Maximum Length*: `15` |
| `phone_number` | `String` | Optional | Phone number associated with the shipping address.<br><br>**Constraints**: *Maximum Length*: `15` |
| `email` | `String` | Optional | Email of the recipient.<br><br>**Constraints**: *Maximum Length*: `255` |
| `company` | `String` | Optional | Name of the customer’s company.<br><br>**Constraints**: *Maximum Length*: `60` |
| `destination_types` | `String` | Optional | Shipping destination of item. Example: Commercial, Residential, Store<br><br>**Constraints**: *Maximum Length*: `25` |
| `destination_code` | `Integer` | Optional | Indicates destination chosen for the transaction. Possible values:<br><br>- 01- Ship to cardholder billing address<br>- 02- Ship to another verified address on file with merchant<br>- 03- Ship to address that is different than billing address<br>- 04- Ship to store (store address should be populated on request)<br>- 05- Digital goods<br>- 06- Travel and event tickets, not shipped<br>- 07- Other |
| `method` | `String` | Optional | Shipping method for the product. Possible values:<br><br>- lowcost: Lowest-cost service<br>- sameday: Courier or same-day service<br>- oneday: Next-day or overnight service<br>- twoday: Two-day service<br>- threeday: Three-day service<br>- pickup: Store pick-up<br>- other: Other shipping method<br>- none: No shipping method because product is a service or subscription<br>  Required for American Express SafeKey (U.S.).<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ship_to = ShipTo.new(
  title: 'title8',
  first_name: 'firstName8',
  middle_name: 'middleName4',
  last_name: 'lastName0',
  address1: 'address16',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

