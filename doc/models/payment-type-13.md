
# Payment Type 13

*This model accepts additional fields of type Object.*

## Structure

`PaymentType13`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`Method13`](../../doc/models/method-13.md) | Optional | - |
| `name` | `String` | Optional | A Payment Type is an agreed means for a payee to receive legal tender from a payer. The way one pays for a commercial financial transaction. Examples: Card, Bank Transfer, Digital, Direct Debit.<br>Possible values:<br><br>- `EWALLET`<br>- `directDebitSepa`<br>- `directDebitBacs`<br><br>#### SEPA/BACS<br><br>Required for mandates services<br><br>#### Paypal<br><br>Required for billing agreements |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_type13 = PaymentType13.new(
  method: Method13.new(
    name: 'name6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  name: 'name2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

