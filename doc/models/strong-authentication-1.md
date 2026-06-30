
# Strong Authentication 1

*This model accepts additional fields of type Object.*

## Structure

`StrongAuthentication1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `issuer_information` | [`PaymentsStrongAuthIssuerInformation`](../../doc/models/payments-strong-auth-issuer-information.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
strong_authentication1 = StrongAuthentication1.new(
  issuer_information: PaymentsStrongAuthIssuerInformation.new(
    risk_analysis_exemption_result: 'riskAnalysisExemptionResult6',
    trusted_merchant_exemption_result: 'trustedMerchantExemptionResult0',
    low_value_exemption_result: 'lowValueExemptionResult8',
    secure_corporate_payment_result: 'secureCorporatePaymentResult2',
    transaction_risk_analysis_exemption_result: 'transactionRiskAnalysisExemptionResult2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

