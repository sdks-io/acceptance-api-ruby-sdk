
# Bank 9

*This model accepts additional fields of type Object.*

## Structure

`Bank9`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `iban` | `String` | Optional | International Bank Account Number (IBAN).<br><br>**Constraints**: *Maximum Length*: `34` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
bank9 = Bank9.new(
  iban: 'iban6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

