
# Strong Authentication 2

*This model accepts additional fields of type Object.*

## Structure

`StrongAuthentication2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `low_value_exemption_indicator` | `String` | Optional | This field will contain the low value exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  ( low value exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be a low value payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `risk_analysis_exemption_indicator` | `String` | Optional | This field will contain the transaction risk analysis exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (TRA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be low risk in accordance with the criteria defined by PSD2/RTS)<br><br>**Constraints**: *Maximum Length*: `1` |
| `trusted_merchant_exemption_indicator` | `String` | Optional | Possible values:<br><br>- `0`  (Trusted merchant exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as it originated at a merchant trusted by the cardholder)<br><br>**Constraints**: *Maximum Length*: `1` |
| `secure_corporate_payment_indicator` | `String` | Optional | This field will contain the secure corporate payment exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (SCA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it as a secure corporate payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `delegated_authentication_exemption_indicator` | `String` | Optional | This field will contain the delegated authentication exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (delegated Authentication exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as authentication has been delegated to other provider (PSP,Acquirer))<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
strong_authentication2 = StrongAuthentication2.new(
  low_value_exemption_indicator: 'lowValueExemptionIndicator6',
  risk_analysis_exemption_indicator: 'riskAnalysisExemptionIndicator4',
  trusted_merchant_exemption_indicator: 'trustedMerchantExemptionIndicator4',
  secure_corporate_payment_indicator: 'secureCorporatePaymentIndicator0',
  delegated_authentication_exemption_indicator: 'delegatedAuthenticationExemptionIndicator0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

