
# Issued By

*This model accepts additional fields of type Object.*

## Structure

`IssuedBy`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `administrative_area` | `String` | Optional | The State or province where the customer’s driver’s license was issued.<br><br>Use the two-character State, Province, and Territory Codes for the United States and Canada.<br><br>**Constraints**: *Maximum Length*: `20` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issued_by = IssuedBy.new(
  administrative_area: 'administrativeArea8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

