
# Amount Details 32

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails32`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total_amount` | `String` | Optional | Grand total for the order. This value cannot be negative. You can include a decimal point (.), but you cannot include any other special characters. Visa Acceptance truncates the amount to the correct number of decimal places<br><br>**Constraints**: *Maximum Length*: `32` |
| `currency` | `String` | Optional | Currency used for the order<br><br>**Constraints**: *Maximum Length*: `3` |
| `discount_amount` | `String` | Optional | Discount amount for the transaction.<br><br>**Constraints**: *Maximum Length*: `32` |
| `shipping_amount` | `String` | Optional | Aggregate shipping charges for the transactions.<br><br>**Constraints**: *Maximum Length*: `32` |
| `shipping_discount_amount` | `String` | Optional | Shipping discount amount for the transaction.<br><br>**Constraints**: *Maximum Length*: `32` |
| `tax_amount` | `String` | Optional | Total tax amount.<br><br>**Constraints**: *Maximum Length*: `32` |
| `insurance_amount` | `String` | Optional | Amount being charged for the insurance fee.<br><br>**Constraints**: *Maximum Length*: `32` |
| `duty_amount` | `String` | Optional | Amount being charged as duty amount.<br><br>**Constraints**: *Maximum Length*: `32` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details32 = AmountDetails32.new(
  total_amount: 'totalAmount6',
  currency: 'currency2',
  discount_amount: 'discountAmount4',
  shipping_amount: 'shippingAmount4',
  shipping_discount_amount: 'shippingDiscountAmount2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

