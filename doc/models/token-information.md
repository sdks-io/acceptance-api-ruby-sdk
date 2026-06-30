
# Token Information

*This model accepts additional fields of type Object.*

## Structure

`TokenInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `jti` | `String` | Optional | TMS Transient Token, 64 hexadecimal id value representing captured payment credentials (including Sensitive Authentication Data, e.g. CVV).<br><br>**Constraints**: *Maximum Length*: `64` |
| `transient_token_jwt` | `String` | Optional | Flex API Transient Token encoded as JWT (JSON Web Token), e.g. Flex microform or Unified Payment checkout result. |
| `payment_instrument` | [`PaymentInstrument1`](../../doc/models/payment-instrument-1.md) | Optional | - |
| `shipping_address` | [`ShippingAddress1`](../../doc/models/shipping-address-1.md) | Optional | - |
| `network_token_option` | `String` | Optional | Indicates whether a payment network token associated with a TMS token should be used for authorization. This field can contain one of following values:<br><br>- `ignore`: Use a tokenized card number for an authorization, even if the TMS token has an associated payment network token.<br>- `prefer`: (Default) Use an associated payment network token for an authorization if the TMS token has one; otherwise, use the tokenized card number. |
| `token_provisioning_information` | [`TokenProvisioningInformation`](../../doc/models/token-provisioning-information.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
token_information = TokenInformation.new(
  jti: 'jti4',
  transient_token_jwt: 'transientTokenJwt2',
  payment_instrument: PaymentInstrument1.new(
    default: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  shipping_address: ShippingAddress1.new(
    default: false,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  network_token_option: 'networkTokenOption8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

