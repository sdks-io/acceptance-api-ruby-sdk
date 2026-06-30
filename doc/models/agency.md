
# Agency

*This model accepts additional fields of type Object.*

## Structure

`Agency`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | International Air Transport Association (IATA) code of travel agency that made the vehicle rental reservation.<br><br>**Constraints**: *Maximum Length*: `8` |
| `name` | `String` | Optional | Name of travel agency that made the reservation.<br><br>**Constraints**: *Maximum Length*: `25` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agency = Agency.new(
  code: 'code4',
  name: 'name6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

