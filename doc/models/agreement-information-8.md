
# Agreement Information 8

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation8`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | Identifier for the mandate.<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>**Constraints**: *Maximum Length*: `50` |
| `e_sign_indicator` | `String` | Optional | **Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information8 = AgreementInformation8.new(
  id: 'id0',
  e_sign_indicator: 'eSignIndicator6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

