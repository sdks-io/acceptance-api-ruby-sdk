
# Seller Protection

*This model accepts additional fields of type Object.*

## Structure

`SellerProtection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `String` | Optional | The kind of seller protection in force for the transaction. This field is<br>returned only when the protection eligibility value is set to<br>ELIGIBLE or PARTIALLY_ELIGIBLE.<br>Possible values<br><br>- ITEM_NOT_RECEIVED_ELIGIBLE: Sellers are protected<br>  against claims for items not received.<br>- UNAUTHORIZED_PAYMENT_ELIGIBLE: Sellers are<br>  protected against claims for unauthorized payments.<br>  One or both values can be returned. |
| `eligibility` | `String` | Optional | Indicates whether the transaction is eligible for seller protection. The values returned are described below.<br>Possible values:<br><br>- `ELIGIBLE`<br>- `PARTIALLY_ELIGIBLE`<br>- `INELIGIBLE`<br>- `NOT_ELIGIBLE`<br><br>**Constraints**: *Maximum Length*: `36` |
| `dispute_categories` | `Array[String]` | Optional | An array of conditions that are covered for the transaction. |
| `eligibility_type` | `String` | Optional | The kind of seller protection in force for the transaction. This field is returned only when the protection_eligibility property is set to ELIGIBLE or PARTIALLY_ELIGIBLE.<br>Possible values:<br><br>- `ITEM_NOT_RECEIVED_ELIGIBLE: Sellers are protected against claims for items not received.`<br>- `UNAUTHORIZED_PAYMENT_ELIGIBLE: Sellers are protected against claims for unauthorized payments.`<br>  One or both values can be returned.<br><br>**Constraints**: *Maximum Length*: `60` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
seller_protection = SellerProtection.new(
  type: 'type2',
  eligibility: 'eligibility6',
  dispute_categories: [
    'disputeCategories5'
  ],
  eligibility_type: 'eligibilityType0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

