
# Token Provisioning Information

*This model accepts additional fields of type Object.*

## Structure

`TokenProvisioningInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `consumer_consent_obtained` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether the user consented to the tokenization of their credentials. Required for card network tokenization in certain markets, such as India.<br>Possible Values:<br><br>- `true`: Consumer has consented to tokenization of their credentials.<br>- `false`: Consumer has not consented to tokenization of their credentials. |
| `multi_factor_authenticated` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether AFA (Additional Factor of Authentication) for the PAN was completed. Required for card network tokenization in certain markets, such as India.<br>Possible Values:<br><br>- `true`: Consumer has been authenticated by the issuer.<br>- `false`: Consumer has not been authenticated by the issuer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_provisioning_information = TokenProvisioningInformation.new(
  consumer_consent_obtained: false,
  multi_factor_authenticated: false,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

