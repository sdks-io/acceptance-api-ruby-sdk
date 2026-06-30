
# Tms Bin Lookup

Bin Information of the PAN provided by BinLookUp Service. This is only retrieved when retrieveBinDetails=true is passed as a query parameter.

*This model accepts additional fields of type Object.*

## Structure

`TmsBinLookup`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_account_information` | [`PaymentAccountInformation1`](../../doc/models/payment-account-information-1.md) | Optional | - |
| `issuer_information` | [`IssuerInformation6`](../../doc/models/issuer-information-6.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tms_bin_lookup = TmsBinLookup.new(
  payment_account_information: PaymentAccountInformation1.new(
    card: Card15.new(
      type: 'type4',
      brand_name: 'brandName8',
      currency: 'currency6',
      max_length: 'maxLength4',
      credential_type: 'credentialType4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    features: Features.new(
      account_funding_source: 'accountFundingSource0',
      account_funding_source_sub_type: 'accountFundingSourceSubType6',
      card_product: 'cardProduct8',
      message_type: 'messageType6',
      acceptance_level: 'acceptanceLevel8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    network: Network.new(
      id: 'id4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  issuer_information: IssuerInformation6.new(
    name: 'name8',
    country: 'country2',
    bin_length: 'binLength8',
    account_prefix: 'accountPrefix6',
    phone_number: 'phoneNumber2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

