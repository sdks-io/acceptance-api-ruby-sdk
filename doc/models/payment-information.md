
# Payment Information

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card`](../../doc/models/card.md) | Optional | - |
| `tokenized_card` | [`TokenizedCard`](../../doc/models/tokenized-card.md) | Optional | - |
| `tokenized_payment_method` | [`TokenizedPaymentMethod`](../../doc/models/tokenized-payment-method.md) | Optional | - |
| `direct_debit` | [`DirectDebit`](../../doc/models/direct-debit.md) | Optional | - |
| `fluid_data` | [`FluidData`](../../doc/models/fluid-data.md) | Optional | - |
| `customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier`](../../doc/models/instrument-identifier.md) | Optional | - |
| `shipping_address` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `legacy_token` | [`LegacyToken`](../../doc/models/legacy-token.md) | Optional | - |
| `bank` | [`Bank`](../../doc/models/bank.md) | Optional | - |
| `options` | [`Options`](../../doc/models/options.md) | Optional | - |
| `payment_type` | [`PaymentType`](../../doc/models/payment-type.md) | Optional | - |
| `initiation_channel` | `String` | Optional | Mastercard-defined code that indicates how the account information was obtained.<br><br>- `00`: Card<br>- `01`: Mobile Network Operator (MNO) controlled removable secure element (SIM or UICC) personalized for use with a mobile phone or smartphone<br>- `02`: Key fob<br>- `03`: Watch using a contactless chip or a fixed (non-removable) secure element not controlled by the MNO<br>- `04`: Mobile tag<br>- `05`: Wristband<br>- `06`: Mobile phone case or sleeve<br>- `07`: Mobile phone or smartphone with a fixed (non-removable) secure element controlled by the MNO,for example, code division multiple access (CDMA)<br>- `08`: Removable secure element not controlled by the MNO, for example, memory card personalized forused with a mobile phone or smartphone<br>- `09`: Mobile Phone or smartphone with a fixed (non-removable) secure element not controlled by the MNO<br>- `10`: MNO controlled removable secure element (SIM or UICC) personalized for use with a tablet or e-book<br>- `11`: Tablet or e-book with a fixed (non-removable) secure element controlled by the MNO<br>- `12`: Removable secure element not controlled by the MNO, for example, memory card personalized foruse with a tablet or e-book<br>- `13`: Tablet or e-book with fixed (non-removable) secure element not controlled by the MNO<br>- `14`: Mobile phone or smartphone with a payment application running in a host processor<br>- `15`: Tablet or e-book with a payment application running in a host processor<br>- `16`: Mobile phone or smartphone with a payment application running in the Trusted ExecutionEnvironment (TEE) of a host processor<br>- `17`: Tablet or e-book with a payment application running in the TEE of a host processor<br>- `18`: Watch with a payment application running in the TEE of a host processor<br>- `19`: Watch with a payment application running in a host processor<br><br>Values from 20–99 exclusively indicate the form factor only without also indicating the storage technology<br><br>- `20`: Card<br>- `21`: Phone e.g. Mobile Phone<br>- `22`: Tablet/e-reader<br>- `23`: Watch/Wristband e.g. Watch or wristband, including a fitness band, smart strap, disposable band, watch add-on, and security/ID band<br>- `24`: Sticker<br>- `25`: PC<br>- `26`: Device Peripheral e.g. mobile phone case or sleeve<br>- `27`: Tag e.g. key fob or mobile tag<br>- `28`: Jewelry e.g. ring, bracelet, necklace and cuff links<br>- `29`: Fashion Accessory e.g. handbag, bag charm and glasses<br>- `30`: Garment e.g. dress<br>- `31`: Domestic Appliance e.g refrigerator, washing machine<br>- `32`: Vehicle e.g. vehicle, including vehicle attached devices<br>- `33`: Media/Gaming Device e.g. media or gaming device, including a set top box, media player and television<br><br>34–99 are reserved for future form factors. Any value in this range may occur within form factor and transaction data without prior notice.<br><br>This field is supported only for Mastercard on Visa Acceptance through VisaNet.<br>When initiation channel is not provided via this API field, the value is extracted from EMV tag 9F6E for Mastercard transactions. To enable this feature please call support.<br><br>#### Used by<br><br>**Authorization**<br>Optional field.<br><br>**Constraints**: *Maximum Length*: `2` |
| `sepa` | [`Sepa`](../../doc/models/sepa.md) | Optional | - |
| `e_wallet` | [`EWallet`](../../doc/models/e-wallet.md) | Optional | - |
| `payment_account_reference` | [`PaymentAccountReference`](../../doc/models/payment-account-reference.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information = PaymentInformation.new(
  card: Card.new(
    number: 'number6',
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    type: 'type4',
    use_as: 'useAs8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_card: TokenizedCard.new(
    number: 'number2',
    expiration_month: 'expirationMonth0',
    expiration_year: 'expirationYear4',
    type: 'type0',
    cryptogram: 'cryptogram0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_payment_method: TokenizedPaymentMethod.new(
    id: 'id0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  direct_debit: DirectDebit.new(
    mandate: Mandate.new(
      clearing_date: 'clearingDate6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  fluid_data: FluidData.new(
    key_serial_number: 'keySerialNumber4',
    descriptor: 'descriptor0',
    value: 'value0',
    encoding: 'encoding0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

