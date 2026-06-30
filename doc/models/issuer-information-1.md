
# Issuer Information 1

*This model accepts additional fields of type Object.*

## Structure

`IssuerInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `exemption_data_raw` | `String` | Optional | Payer authentication exemption indicator for Carte Bancaire exemptions.<br>This is used with unbundled authentication and authorizations calls, for example: "low fraud merchant program".<br>The value for this field maps to the value returned in the payer authentication API response field -<br>`consumerAuthenticationInformation.exemptionDataRaw`.<br><br>**Constraints**: *Maximum Length*: `4` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer_information1 = IssuerInformation1.new(
  exemption_data_raw: 'exemptionDataRaw4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

