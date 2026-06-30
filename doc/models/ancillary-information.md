
# Ancillary Information

*This model accepts additional fields of type Object.*

## Structure

`AncillaryInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ticket_number` | `String` | Optional | Ticket number, which consists of the carrier code, form, and serial number, without the check digit.<br>**Important** This field is required in the U.S. in order for you to qualify for either the<br>custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF) program.<br>Format: English characters only.<br>Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `passenger_name` | `String` | Optional | Name of the passenger. If the passenger’s name is not available, this value is the cardholder’s name. If neither the passenger’s name nor the cardholder’s name is available,<br>this value is a description of the ancillary purchase.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF)<br>program.<br>Format: English characters only.<br>Optional field for ancillary service.<br><br>**Constraints**: *Maximum Length*: `20` |
| `connected_ticket_number` | `String` | Optional | Number for the airline ticket to which the ancillary purchase is connected.<br><br>If this purchase has a connection or relationship to another purchase such as a baggage fee for a passenger transport ticket, this field must contain the ticket number for the other purchase.<br><br>For a stand-alone purchase, the value for this field must be the same as the value for the `travelInformation.transit.airline.ancillaryInformation.ticketNumber` field.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom payment service (CPS) or the electronic interchange reimbursement fee (EIRF)<br>program.<br>Format: English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `credit_reason_indicator` | `String` | Optional | Reason for the credit.<br>Possible values:<br><br>- `A`: Cancellation of the ancillary passenger transport purchase.<br>- `B`: Cancellation of the airline ticket and the passenger transport ancillary purchase.<br>- `C`: Cancellation of the airline ticket.<br>- `O`: Other.<br>- `P`: Partial refund of the airline ticket.<br>  Format: English characters only.<br>  Optional field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `15` |
| `service` | [`Array[Service]`](../../doc/models/service.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
ancillary_information = AncillaryInformation.new(
  ticket_number: 'ticketNumber0',
  passenger_name: 'passengerName6',
  connected_ticket_number: 'connectedTicketNumber0',
  credit_reason_indicator: 'creditReasonIndicator8',
  service: [
    Service.new(
      category_code: 'categoryCode0',
      sub_category_code: 'subCategoryCode2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    Service.new(
      category_code: 'categoryCode0',
      sub_category_code: 'subCategoryCode2',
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

