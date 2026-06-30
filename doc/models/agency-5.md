
# Agency 5

*This model accepts additional fields of type Object.*

## Structure

`Agency5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `start_date` | `String` | Optional | The start date of the agency's service. |
| `end_date` | `String` | Optional | The end date of the agency's service. |
| `change_of_guest` | `String` | Optional | Indicates if there is a change of guest. |
| `country_code` | `String` | Optional | The country code of the agency. |
| `locality` | `String` | Optional | The locality of the agency. |
| `postal_code` | `String` | Optional | The postal code of the agency. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agency5 = Agency5.new(
  start_date: 'startDate2',
  end_date: 'endDate4',
  change_of_guest: 'changeOfGuest2',
  country_code: 'countryCode2',
  locality: 'locality2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

