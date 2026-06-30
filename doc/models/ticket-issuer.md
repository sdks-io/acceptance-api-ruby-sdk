
# Ticket Issuer

*This model accepts additional fields of type Object.*

## Structure

`TicketIssuer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | IATA2 airline code.<br>Format: English characters only.<br>Required for Mastercard; optional for all other card types.<br><br>**Constraints**: *Maximum Length*: `4` |
| `name` | `String` | Optional | Name of the ticket issuer. If you do not include this field,<br>Visa Acceptance uses the value for your merchant name that is in the Visa Acceptance merchant configuration database.<br><br>**Constraints**: *Maximum Length*: `20` |
| `address` | `String` | Optional | Address of the company issuing the ticket.<br><br>**Constraints**: *Maximum Length*: `16` |
| `locality` | `String` | Optional | City in which the transaction occurred.<br>If the name of the city exceeds 18 characters, use meaningful abbreviations.<br>Format: English characters only.<br>Optional request field.<br><br>**Constraints**: *Maximum Length*: `18` |
| `administrative_area` | `String` | Optional | State in which transaction occured.<br><br>**Constraints**: *Maximum Length*: `18` |
| `postal_code` | `String` | Optional | Zip code of the city in which transaction occured.<br><br>**Constraints**: *Maximum Length*: `15` |
| `country` | `String` | Optional | Country in which transaction occured.<br><br>**Constraints**: *Maximum Length*: `18` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ticket_issuer = TicketIssuer.new(
  code: 'code4',
  name: 'name6',
  address: 'address2',
  locality: 'locality6',
  administrative_area: 'administrativeArea2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

