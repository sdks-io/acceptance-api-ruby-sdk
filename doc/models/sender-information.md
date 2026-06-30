
# Sender Information

*This model accepts additional fields of type Object.*

## Structure

`SenderInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `first_name` | `String` | Optional | First name of the sender.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported.Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `middle_name` | `String` | Optional | Middle name of the sender.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `30` |
| `last_name` | `String` | Optional | Last name of the sender.<br>This field is applicable for AFT and OCT transactions.<br><br>Only alpha numeric values are supported. Special characters not in the standard ASCII character set, are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `address_1` | `String` | Optional | The street address of the sender.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `35` |
| `locality` | `String` | Optional | The city or locality of the sender.<br>This field is applicable for AFT transactions.<br><br>Only alpha numeric values are supported.<br>Special characters not in the standard ASCII character set are not supported and will be stripped before being sent to sent to the processor.<br><br>**Constraints**: *Maximum Length*: `25` |
| `administrative_area` | `String` | Optional | The state or province of the sender.<br>This field is applicable for AFT transactions when the sender country is US or CA. Else it is optional.<br><br>Must be a two character value<br><br>**Constraints**: *Maximum Length*: `2` |
| `country_code` | `String` | Optional | The country associated with the address of the sender.<br>This field is applicable for AFT transactions.<br><br>Must be a two character ISO country code.<br>For example, see [ISO Country Code](<br><br>**Constraints**: *Maximum Length*: `2` |
| `alias_name` | `String` | Optional | Sender's alias name.<br><br>**Constraints**: *Maximum Length*: `50` |
| `reference_number` | `String` | Optional | This field is applicable for AFT transactions.<br><br>Contains a transaction reference number provided by the Merchant. Only alpha numeric values are supported.<br><br>**Constraints**: *Maximum Length*: `19` |
| `account` | [`Account1`](../../doc/models/account-1.md) | Optional | - |
| `postal_code` | `String` | Optional | Postal code of sender.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
sender_information = SenderInformation.new(
  first_name: 'firstName4',
  middle_name: 'middleName8',
  last_name: 'lastName4',
  address1: 'address18',
  locality: 'locality0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

