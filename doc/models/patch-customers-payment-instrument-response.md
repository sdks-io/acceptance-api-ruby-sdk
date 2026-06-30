
# Patch Customers Payment Instrument Response

*This model accepts additional fields of type Object.*

## Structure

`PatchCustomersPaymentInstrumentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `links` | [`Links20`](../../doc/models/links-20.md) | Optional, Read-only | - |
| `id` | `String` | Optional | The Id of the Payment Instrument Token.<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `32` |
| `object` | `String` | Optional, Read-only | The type.<br><br>Possible Values:<br><br>- paymentInstrument |
| `default` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether customer payment instrument is the dafault.<br>Possible Values:<br><br>- `true`: Payment instrument is customer's default.<br>- `false`: Payment instrument is not customer's default. |
| `state` | `String` | Optional, Read-only | Issuers state for the card number.<br>Possible Values:<br><br>- ACTIVE<br>- CLOSED : The account has been closed. |
| `type` | `String` | Optional, Read-only | The type of Payment Instrument.<br>Possible Values:<br><br>- cardHash |
| `bank_account` | [`BankAccount`](../../doc/models/bank-account.md) | Optional | - |
| `card` | [`Card12`](../../doc/models/card-12.md) | Optional | - |
| `buyer_information` | [`BuyerInformation13`](../../doc/models/buyer-information-13.md) | Optional | - |
| `bill_to` | [`BillTo15`](../../doc/models/bill-to-15.md) | Optional | - |
| `processing_information` | [`TmsPaymentInstrumentProcessingInfo`](../../doc/models/tms-payment-instrument-processing-info.md) | Optional | - |
| `merchant_information` | [`MerchantInformation18`](../../doc/models/merchant-information-18.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier10`](../../doc/models/instrument-identifier-10.md) | Optional | - |
| `metadata` | [`Metadata1`](../../doc/models/metadata-1.md) | Optional, Read-only | - |
| `embedded` | [`Embedded9`](../../doc/models/embedded-9.md) | Optional, Read-only | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
patch_customers_payment_instrument_response = PatchCustomersPaymentInstrumentResponse.new(
  links: Links20.new(
    mself: Self19.new(
      href: 'href0',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    customer: Self18.new(
      href: 'href2',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  id: 'id6',
  object: 'paymentInstrument',
  default: false,
  state: 'ACTIVE',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

