
# Agreement Information 10

*This model accepts additional fields of type Object.*

## Structure

`AgreementInformation10`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `indicator` | `String` | Optional | Indicates whether the transaction is a billing<br>agreement. Possible values<br><br>- true<br>- false (default) |
| `description` | `String` | Optional | Description of the billing agreement |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
agreement_information10 = AgreementInformation10.new(
  indicator: 'indicator0',
  description: 'description0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

