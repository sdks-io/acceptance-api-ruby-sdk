
# Acquirer Information

*This model accepts additional fields of type Object.*

## Structure

`AcquirerInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acquirer_bin` | `String` | Optional | Acquirer bank ID number that  corresponds to a certificate that Visa Acceptance already has.This ID has this format. 4XXXXX for Visa and 5XXXXX for Mastercard.<br><br>**Constraints**: *Maximum Length*: `11` |
| `country` | `String` | Optional | Issuers need to be aware of the Acquirer's Country Code when the Acquirer country differs from the Merchant country and the Acquirer is in the EEA (European Economic Area).<br><br>**Constraints**: *Maximum Length*: `2` |
| `password` | `String` | Optional | Registered password for the Visa directory server.<br><br>**Constraints**: *Maximum Length*: `8` |
| `merchant_id` | `String` | Optional | Username for the visa directory server that is created when your acquirer sets up your account. This ID might be the same as your merchant ID. the username can be 15 or 23 characters.<br><br>**Constraints**: *Maximum Length*: `15` |
| `acquirer_merchant_id` | `String` | Optional | Acquirer assigned merchant id. Check if your processor supports this field.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
acquirer_information = AcquirerInformation.new(
  acquirer_bin: 'acquirerBin6',
  country: 'country4',
  password: 'password4',
  merchant_id: 'merchantId6',
  acquirer_merchant_id: 'acquirerMerchantId2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

