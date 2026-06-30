
# Consumer Authentication Information 4

*This model accepts additional fields of type Object.*

## Structure

`ConsumerAuthenticationInformation4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `eci_raw` | `String` | Optional | Raw electronic commerce indicator (ECI).<br><br>**Constraints**: *Maximum Length*: `2` |
| `cavv` | `String` | Optional | Cardholder authentication verification value (CAVV).<br><br>**Constraints**: *Maximum Length*: `40` |
| `xid` | `String` | Optional | Transaction identifier.<br><br>**Constraints**: *Maximum Length*: `40` |
| `transaction_id` | `String` | Optional | Payer auth Transaction identifier. |
| `strong_authentication` | [`StrongAuthentication2`](../../doc/models/strong-authentication-2.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
consumer_authentication_information4 = ConsumerAuthenticationInformation4.new(
  eci_raw: 'eciRaw8',
  cavv: 'cavv4',
  xid: 'xid6',
  transaction_id: 'transactionId8',
  strong_authentication: StrongAuthentication2.new(
    low_value_exemption_indicator: 'lowValueExemptionIndicator0',
    risk_analysis_exemption_indicator: 'riskAnalysisExemptionIndicator0',
    trusted_merchant_exemption_indicator: 'trustedMerchantExemptionIndicator0',
    secure_corporate_payment_indicator: 'secureCorporatePaymentIndicator6',
    delegated_authentication_exemption_indicator: 'delegatedAuthenticationExemptionIndicator6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

