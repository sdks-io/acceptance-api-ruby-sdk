
# Customer 2

*This model accepts additional fields of type Object.*

## Structure

`Customer2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `personal_id_result` | `String` | Optional | Personal identifier result. This field is supported only for Redecard in Brazil for Visa Acceptance Latin<br>American Processing. If you included `buyerInformation.personalIdentification[].ID` in the request, this<br>value indicates whether or not `buyerInformation.personalIdentification[].ID` matched a value in a record<br>on file. Returned only when the personal ID result is returned by the processor.<br><br>Possible values:<br><br>- `Y`: Match<br>- `N`: No match<br>- `K`: Not supported<br>- `U`: Unknown<br>- `Z`: No response returned<br>  **Note** Visa Acceptance Latin American Processing is the name of a specific processing connection that Visa Acceptance supports. In the Visa Acceptance API documentation, Visa Acceptance Latin American Processing does not refer to the general topic of processing in Latin America.The information in this field description is for the specific processing<br>  connection called Visa Acceptance Latin American Processing. It is not for any other Latin American processors that Visa Acceptance supports.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
customer2 = Customer2.new(
  personal_id_result: 'personalIdResult4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

