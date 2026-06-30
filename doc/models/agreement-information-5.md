
# Agreement Information 5

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation5`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agreement_id` | `String` | Optional | The identifier for the billing agreement. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information5 = AgreementInformation5.new(
  agreement_id: 'agreementId4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

