
# Issuer Information

*This model accepts additional fields of type Object.*

## Structure

`IssuerInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `discretionary_data` | `String` | Optional | Data defined by the issuer.<br><br>The value for this reply field will probably be the same as the value that you submitted in the authorization request, but it is possible for the processor, issuer, or acquirer to modify the value.<br><br>This field is supported only for Visa transactions on **Visa Acceptance through VisaNet**.<br><br>**Constraints**: *Maximum Length*: `255` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer_information = IssuerInformation.new(
  discretionary_data: 'discretionaryData6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

