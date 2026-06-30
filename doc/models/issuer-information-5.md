
# Issuer Information 5

*This model accepts additional fields of type Object.*

## Structure

`IssuerInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Name of the card issuer provided by the processor.<br><br>**Constraints**: *Maximum Length*: `20` |
| `code` | `String` | Optional | Unique code for card issuer provided by the processor.<br><br>**Constraints**: *Maximum Length*: `10` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer_information5 = IssuerInformation5.new(
  name: 'name2',
  code: 'code0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

