
# Payment Type 22

*This model accepts additional fields of type Object.*

## Structure

`PaymentType22`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | A Payment Type is an agreed means for a payee to receive legal tender from a payer. The way one pays for a commercial financial transaction. Examples: Card, Bank Transfer, Digital, Direct Debit.<br>Possible values:<br><br>- `CARD` (use this for a PIN debit transaction)<br>- `CHECK` (use this for all eCheck payment transactions - ECP Debit, ECP Follow-on Credit, ECP StandAlone Credit)<br>- `bankTransfer` (use for Online Bank Transafer for methods such as P24, iDeal, Estonia Bank, KCP)<br>- `localCard` (KCP Local card via Altpay)<br>- `carrierBilling` (KCP Carrier Billing via Altpay) |
| `type` | `String` | Optional | Indicates the payment type used in this payment transaction. Example: credit card, check |
| `method` | `String` | Optional | Indicates the payment method used in this payment transaction. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_type22 = PaymentType22.new(
  name: 'name6',
  type: 'type4',
  method: 'method0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

