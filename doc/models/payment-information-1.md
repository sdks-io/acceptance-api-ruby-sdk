
# Payment Information 1

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card1`](../../doc/models/card-1.md) | Optional | - |
| `tokenized_card` | [`TokenizedCard1`](../../doc/models/tokenized-card-1.md) | Optional | - |
| `tokenized_payment_method` | [`TokenizedPaymentMethod1`](../../doc/models/tokenized-payment-method-1.md) | Optional | - |
| `account_features` | [`AccountFeatures`](../../doc/models/account-features.md) | Optional | - |
| `bank` | [`Bank1`](../../doc/models/bank-1.md) | Optional | - |
| `customer` | [`Customer`](../../doc/models/customer.md) | Optional | - |
| `payment_instrument` | [`PaymentInstrument`](../../doc/models/payment-instrument.md) | Optional | - |
| `instrument_identifier` | [`InstrumentIdentifier2`](../../doc/models/instrument-identifier-2.md) | Optional | - |
| `shipping_address` | [`ShippingAddress`](../../doc/models/shipping-address.md) | Optional | - |
| `scheme` | `String` | Optional | Subtype of card account. This field can contain one of the following values:<br><br>- Maestro International<br>- Maestro UK Domestic<br>- MasterCard Credit<br>- MasterCard Debit<br>- Visa Credit<br>- Visa Debit<br>- Visa Electron<br><br>**Note** Additional values may be present.<br><br>**Constraints**: *Maximum Length*: `255` |
| `bin` | `String` | Optional | Credit card BIN (the first six digits of the credit card).Derived either from the `cc_bin` request field<br>or from the first six characters of the `customer_cc_num` field.<br><br>**Constraints**: *Maximum Length*: `255` |
| `account_type` | `String` | Optional | Type of payment card account. This field can refer to a credit card, debit card, or prepaid card<br>account type.<br><br>**Constraints**: *Maximum Length*: `255` |
| `issuer` | `String` | Optional | Name of the bank or entity that issued the card account.<br><br>**Constraints**: *Maximum Length*: `255` |
| `bin_country` | `String` | Optional | Country (two-digit country code) associated with the BIN of the customer’s card used for the payment.<br>Returned if the information is available. Use this field for additional information when reviewing orders.<br>This information is also displayed in the details page of the Visa Acceptance Business Center.<br><br>**Constraints**: *Maximum Length*: `255` |
| `e_wallet` | [`EWallet1`](../../doc/models/e-wallet-1.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information1 = PaymentInformation1.new(
  card: Card1.new(
    suffix: 'suffix4',
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    type: 'type4',
    prefix: 'prefix4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_card: TokenizedCard1.new(
    prefix: 'prefix8',
    suffix: 'suffix0',
    type: 'type0',
    assurance_level: 'assuranceLevel6',
    expiration_month: 'expirationMonth0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_payment_method: TokenizedPaymentMethod1.new(
    id: 'id0',
    status: 'status2',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  account_features: AccountFeatures.new(
    account_type: 'accountType8',
    account_status: 'accountStatus6',
    balances: [
      Balance.new(
        account_type: 'accountType0',
        amount: 'amount2',
        amount_type: 'amountType2',
        currency: 'currency0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      Balance.new(
        account_type: 'accountType0',
        amount: 'amount2',
        amount_type: 'amountType2',
        currency: 'currency0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      ),
      Balance.new(
        account_type: 'accountType0',
        amount: 'amount2',
        amount_type: 'amountType2',
        currency: 'currency0',
        additional_properties: {
          'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
        }
      )
    ],
    balance_amount: 'balanceAmount0',
    balance_amount_type: 'balanceAmountType8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bank: Bank1.new(
    account: Account2.new(
      corrected_account_number: 'correctedAccountNumber4',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    corrected_routing_number: 'correctedRoutingNumber0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

