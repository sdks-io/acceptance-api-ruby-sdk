
# Payment Account Reference

*This model accepts additional fields of type Object.*

## Structure

`PaymentAccountReference`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | A Payment Account Reference number (PAR) is a unique reference value associated with a specific card holder PAN. It identifies the card account, not just a card. PAR is a non-payment identifier that can be associated to PANs and tokens, as defined by EMVCo. PAR allows all participants in the payments chain to have a single, non-sensitive value assigned to a consumer. This value can be used in place of sensitive card holder identification fields, and transmitted across the payments ecosystem to facilitate card holder identification.<br><br>**Constraints**: *Maximum Length*: `29` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
payment_account_reference = PaymentAccountReference.new(
  id: 'id8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

