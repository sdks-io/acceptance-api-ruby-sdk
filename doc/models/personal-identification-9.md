
# Personal Identification 9

*This model accepts additional fields of type Object.*

## Structure

`PersonalIdentification9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | The value of the identification type.<br><br>**Constraints**: *Maximum Length*: `26` |
| `type` | `String` | Optional | The type of the identification.<br><br>Possible Values:<br><br>- driver license |
| `issued_by` | [`IssuedBy`](../../doc/models/issued-by.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
personal_identification9 = PersonalIdentification9.new(
  id: 'id4',
  type: 'type6',
  issued_by: IssuedBy.new(
    administrative_area: 'administrativeArea4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

