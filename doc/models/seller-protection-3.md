
# Seller Protection 3

*This model accepts additional fields of type Object.*

## Structure

`SellerProtection3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `eligibilty` | `String` | Optional | The level of seller protection in force for the transaction.<br>Possible values:<br><br>- `ELIGIBLE`<br>- `PARTIALLY_ELIGIBLE`<br>- `INELIGIBLE`<br><br>**Constraints**: *Maximum Length*: `60` |
| `type` | `String` | Optional | The kind of seller protection in force for the transaction. This field is returned only when the protection eligibility is set to ELIGIBLE or PARTIALLY_ELIGIBLE.<br>Possible values:<br><br>- `ITEM_NOT_RECEIVED_ELIGIBLE: Sellers are protected against claims for items not received.`<br>- `UNAUTHORIZED_PAYMENT_ELIGIBLE: Sellers are protected against claims for unauthorized payments.One or both values can be returned.`<br><br>**Constraints**: *Maximum Length*: `60` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
seller_protection3 = SellerProtection3.new(
  eligibilty: 'eligibilty6',
  type: 'type6',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

