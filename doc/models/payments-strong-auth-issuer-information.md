
# Payments Strong Auth Issuer Information

*This model accepts additional fields of type Object.*

## Structure

`PaymentsStrongAuthIssuerInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `risk_analysis_exemption_result` | `String` | Optional | Possible values: Visa Platform Connect<br><br>- `8401` Merchant not participating in Visa Trusted Listing Program.<br>- `8402` Issuer not participating in Visa Trusted Listing Program.<br>- `8403` Cardholder has not trusted the merchant (supplied by Visa Net).<br>- `8404` Indeterminate or invalid issuer response.<br>- `8473` Cardholder has not trusted the merchant (issuer-supplied).<br>- `8474` Did not meet the exemption criteria (issuer-supplied).<br><br>Upto 20 Values may be received in a transaction.<br><br>**Constraints**: *Maximum Length*: `80` |
| `trusted_merchant_exemption_result` | `String` | Optional | Possible values: Visa Platform Connect<br><br>- `2` Trusted merchant exemption validated/honored.<br>- `3` Trusted merchant exemption failed validation/not honored.<br><br>**Constraints**: *Maximum Length*: `4` |
| `low_value_exemption_result` | `String` | Optional | This will be the value returned by Visanet when low value exemption has been requested.<br><br>Valid values: Visa Platform Connect<br><br>- `2` Low value exemption validated/honored<br>- `3` Low value exemption failed validation/not honored<br><br>**Constraints**: *Maximum Length*: `1` |
| `secure_corporate_payment_result` | `String` | Optional | This will be the value returned by Visanet when secure corporate payment (scp) exemption has been requested.<br><br>Valid values: Visa Platform Connect<br><br>- `2` Secure corporate payment exemption validated/honored<br>- `3` Secure corporate payment exemption failed validation/not honored<br><br>**Constraints**: *Maximum Length*: `1` |
| `transaction_risk_analysis_exemption_result` | `String` | Optional | This will be the value returned by Visanet when transaction risk analysis (TRA) exemption has been requested.<br><br>Valid values: Visa Platform Connect<br><br>- `2` transaction risk analysis (TRA) exemption validated/honored<br>- `3` transaction risk analysis (TRA) exemption failed validation/not honored<br><br>**Constraints**: *Maximum Length*: `1` |
| `delegated_authentication_result` | `String` | Optional | This will be the value returned by Visanet when delegated authentication has been requested.<br><br>**Constraints**: *Maximum Length*: `1` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payments_strong_auth_issuer_information = PaymentsStrongAuthIssuerInformation.new(
  risk_analysis_exemption_result: 'riskAnalysisExemptionResult2',
  trusted_merchant_exemption_result: 'trustedMerchantExemptionResult6',
  low_value_exemption_result: 'lowValueExemptionResult2',
  secure_corporate_payment_result: 'secureCorporatePaymentResult8',
  transaction_risk_analysis_exemption_result: 'transactionRiskAnalysisExemptionResult8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

