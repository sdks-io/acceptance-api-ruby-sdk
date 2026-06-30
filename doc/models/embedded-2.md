
# Embedded 2

*This model accepts additional fields of type Object.*

## Structure

`Embedded2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bin_lookup` | [`BinLookup`](../../doc/models/bin-lookup.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
embedded2 = Embedded2.new(
  bin_lookup: BinLookup.new(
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
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

