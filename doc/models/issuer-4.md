
# Issuer 4

*This model accepts additional fields of type Object.*

## Structure

`Issuer4`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `payment_account_reference` | `String` | Optional, Read-only | This reference number serves as a link to the cardholder account and to all transactions for that account.<br><br>**Constraints**: *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
issuer4 = Issuer4.new(
  payment_account_reference: 'paymentAccountReference2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

