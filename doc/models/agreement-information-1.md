
# Agreement Information 1

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `agreement_id` | `String` | Optional | Value of the returned in the billing agreement service response.<br><br>**Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information1 = AgreementInformation1.new(
  agreement_id: 'agreementId8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

