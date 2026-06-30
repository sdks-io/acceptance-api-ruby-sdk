
# Payment Information 16

*This model accepts additional fields of type Object.*

## Structure

`PaymentInformation16`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card` | [`Card7`](../../doc/models/card-7.md) | Optional | - |
| `tokenized_card` | [`TokenizedCard5`](../../doc/models/tokenized-card-5.md) | Optional | - |
| `payment_type` | [`PaymentType13`](../../doc/models/payment-type-13.md) | Optional | - |
| `bank` | [`Bank7`](../../doc/models/bank-7.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_information16 = PaymentInformation16.new(
  card: Card7.new(
    expiration_month: 'expirationMonth4',
    expiration_year: 'expirationYear0',
    number: 'number6',
    security_code: 'securityCode2',
    type: 'type4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  tokenized_card: TokenizedCard5.new(
    cryptogram: 'cryptogram0',
    expiration_month: 'expirationMonth0',
    expiration_year: 'expirationYear4',
    number: 'number2',
    transaction_type: 'transactionType4',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  payment_type: PaymentType13.new(
    method: Method13.new(
      name: 'name6',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    name: 'name6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  bank: Bank7.new(
    account: Account9.new(
      number: 'number8',
      additional_properties: {
        'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
      }
    ),
    iban: 'iban2',
    swift_code: 'swiftCode0',
    scheme: 'scheme8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

