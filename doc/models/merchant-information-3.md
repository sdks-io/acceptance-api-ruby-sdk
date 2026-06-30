
# Merchant Information 3

*This model accepts additional fields of type Object.*

## Structure

`MerchantInformation3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_descriptor` | [`MerchantDescriptor`](../../doc/models/merchant-descriptor.md) | Optional | - |
| `card_acceptor_reference_number` | `String` | Optional | Reference number that facilitates card acceptor/corporation communication and record keeping.<br><br>**Constraints**: *Maximum Length*: `25` |
| `category_code` | `Integer` | Optional | The value for this field is a four-digit number that the payment card industry uses to classify<br>merchants into market segments. A payment card company assigned one or more of these values to your business when you started<br>accepting the payment card company’s cards. When you do not include this field in your request, Visa Acceptance uses the value in your<br>Visa Acceptance account.<br><br>#### Visa Acceptance through VisaNet<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP01 TCR4<br>- Position: 150-153<br>- Field: Merchant Category Code<br><br>**Constraints**: `<= 9999` |
| `vat_registration_number` | `String` | Optional | Your government-assigned tax identification number.<br><br>#### Tax Calculation<br><br>Required field for value added tax only. Not applicable to U.S. and Canadian taxes.<br><br>#### Visa Acceptance through VisaNet<br><br>For CtV processors, the maximum length is 20.<br><br>**Constraints**: *Maximum Length*: `21` |
| `service_fee_descriptor` | [`ServiceFeeDescriptor`](../../doc/models/service-fee-descriptor.md) | Optional | - |
| `tax_id` | `String` | Optional | Your Cadastro Nacional da Pessoa Jurídica (CNPJ) number.<br><br>This field is supported only for BNDES transactions on Visa Acceptance through VisaNet.<br><br>The value for this field corresponds to the following data in the TC 33 capture file5:<br><br>- Record: CP07 TCR6<br>- Position: 40-59<br>- Field: BNDES Reference Field 1<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
merchant_information3 = MerchantInformation3.new(
  merchant_descriptor: MerchantDescriptor.new(
    name: 'name2',
    alternate_name: 'alternateName0',
    contact: 'contact0',
    address1: 'address10',
    locality: 'locality2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  card_acceptor_reference_number: 'cardAcceptorReferenceNumber0',
  category_code: 8999,
  vat_registration_number: 'vatRegistrationNumber0',
  service_fee_descriptor: ServiceFeeDescriptor.new(
    name: 'name6',
    contact: 'contact6',
    state: 'state2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

