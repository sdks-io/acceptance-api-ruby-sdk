
# Service

*This model accepts additional fields of type Object.*

## Structure

`Service`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category_code` | `String` | Optional | Category code for the ancillary service that is provided. Obtain the codes from the International<br>Air Transport Association (IATA).<br>**Note** `#` is either 0, 1, 2, or 3.<br>**Important** This field is required in the U.S. in order for you to qualify for either the custom<br>payment service (CPS) or the electronic interchange reimbursement fee (EIRF)program.<br>Format: English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `sub_category_code` | `String` | Optional | Subcategory code for the ancillary service category. Obtain the codes from the International<br>Air Transport Association (IATA).<br>**Note** `#` is either 0, 1, 2, or 3.<br>Format  English characters only.<br>Optional request field for ancillary services.<br><br>**Constraints**: *Maximum Length*: `4` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
service = Service.new(
  category_code: 'categoryCode0',
  sub_category_code: 'subCategoryCode2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

