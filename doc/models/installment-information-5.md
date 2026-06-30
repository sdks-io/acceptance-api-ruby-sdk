
# Installment Information 5

*This model accepts additional fields of type Object.*

## Structure

`InstallmentInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `identifier` | `String` | Optional | Identifier<br><br>**Constraints**: *Maximum Length*: `100` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
installment_information5 = InstallmentInformation5.new(
  identifier: 'identifier4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

