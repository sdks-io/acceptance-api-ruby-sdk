
# Amount Details 12

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails12`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `settlement_amount` | `String` | Optional | This is a multicurrency field. It contains the transaction amount (field 4), converted to the Currency used to bill the cardholder’s account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `12` |
| `settlement_currency` | `String` | Optional | This is a multicurrency-only field. It contains a 3-digit numeric code that identifies the currency used by the issuer to bill the cardholder's account.<br>This field is returned for OCT transactions.<br><br>**Constraints**: *Maximum Length*: `3` |
| `exchange_rate` | `String` | Optional | Exchange rate returned by the DCC service. Includes a decimal point and a maximum of 4 decimal places.<br><br>**Constraints**: *Maximum Length*: `13` |
| `foreign_amount` | `String` | Optional | Set this field to the converted amount that was returned by the DCC provider.<br><br>**Constraints**: *Maximum Length*: `15` |
| `foreign_currency` | `String` | Optional | Set this field to the converted amount that was returned by the DCC provider.<br><br>**Constraints**: *Maximum Length*: `5` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details12 = AmountDetails12.new(
  settlement_amount: 'settlementAmount4',
  settlement_currency: 'settlementCurrency2',
  exchange_rate: 'exchangeRate0',
  foreign_amount: 'foreignAmount2',
  foreign_currency: 'foreignCurrency6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

