
# Strong Authentication

*This model accepts additional fields of type Object.*

## Structure

`StrongAuthentication`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `issuer_information` | [`IssuerInformation1`](../../doc/models/issuer-information-1.md) | Optional | - |
| `low_value_exemption_indicator` | `String` | Optional | This field will contain the low value exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  ( low value exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be a low value payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `risk_analysis_exemption_indicator` | `String` | Optional | This field will contain the transaction risk analysis exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (TRA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it to be low risk in accordance with the criteria defined by PSD2/RTS)<br><br>**Constraints**: *Maximum Length*: `1` |
| `trusted_merchant_exemption_indicator` | `String` | Optional | Possible values:<br><br>- `0`  (Trusted merchant exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as it originated at a merchant trusted by the cardholder)<br><br>**Constraints**: *Maximum Length*: `1` |
| `secure_corporate_payment_indicator` | `String` | Optional | This field will contain the secure corporate payment exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (SCA exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as the merchant/acquirer has determined it as a secure corporate payment)<br><br>**Constraints**: *Maximum Length*: `1` |
| `delegated_authentication_exemption_indicator` | `String` | Optional | This field will contain the delegated authentication exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (delegated Authentication exemption does not apply to the transaction)<br>- `1` (Transaction exempt from SCA as authentication has been delegated to other provider (PSP,Acquirer))<br><br>**Constraints**: *Maximum Length*: `1` |
| `outage_exemption_indicator` | `String` | Optional | This field will contain the outage exemption indicator with one of the following values:<br>Possible values:<br><br>- `0`  (Outage Authentication exemption does not apply to the transaction)<br>- `1` (Outage exempt from SCA as authentication could not be done due to outage)<br><br>**Constraints**: *Maximum Length*: `1` |
| `authentication_indicator` | `String` | Optional | Indicates the type of Authentication request<br><br>01 - Payment transaction<br><br>02 - Recurring transaction<br><br>03 - Installment transaction<br><br>04 - Add card<br><br>05 - Maintain card<br><br>06 - Cardholder verification as part of EMV token ID and V<br><br>**Constraints**: *Maximum Length*: `2` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
strong_authentication = StrongAuthentication.new(
  issuer_information: IssuerInformation1.new(
    exemption_data_raw: 'exemptionDataRaw0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  low_value_exemption_indicator: 'lowValueExemptionIndicator2',
  risk_analysis_exemption_indicator: 'riskAnalysisExemptionIndicator8',
  trusted_merchant_exemption_indicator: 'trustedMerchantExemptionIndicator8',
  secure_corporate_payment_indicator: 'secureCorporatePaymentIndicator4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

