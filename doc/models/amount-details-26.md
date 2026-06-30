
# Amount Details 26

*This model accepts additional fields of type Object.*

## Structure

`AmountDetails26`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total_amount` | `String` | Optional | Grand total for the order. This value cannot be negative. You can include a decimal point (.), but you cannot include any other special characters. Visa Acceptance truncates the amount to the correct number of decimal places<br><br>**Constraints**: *Maximum Length*: `10` |
| `currency` | `String` | Optional | Currency used for the order<br><br>**Constraints**: *Maximum Length*: `5` |
| `sub_total_amount` | `String` | Optional | Shipping discount amount for the transaction. If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `handling_amount` | `String` | Optional | Aggregate handling charges for the transaction. If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `shipping_amount` | `String` | Optional | Aggregate shipping charges for the transaction If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `shipping_discount_amount` | `String` | Optional | Shipping discount amount for the transaction. If this amount has changed since the initial sessions request, you must include the new value in the order request. You must also include all additional amount fields that apply to the order and ensure the total amount equals the purchaseTotals_grandTotalAmount value.<br><br>**Constraints**: *Maximum Length*: `15` |
| `tax_amount` | `String` | Optional | Total tax amount. When the purchaseTotals_ taxAmount and ap_subtotalAmount fields are included in the request, do not include the tax amount as part of the subtotal amount calculation.<br><br>**Constraints**: *Maximum Length*: `10` |
| `insurance_amount` | `String` | Optional | Amount being charged for the insurance fee. Only supported when the payment_method is set to paypal.<br><br>**Constraints**: *Maximum Length*: `15` |
| `gift_wrap_amount` | `String` | Optional | Amount being charged as gift wrap fee.<br><br>**Constraints**: *Maximum Length*: `15` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
amount_details26 = AmountDetails26.new(
  total_amount: 'totalAmount0',
  currency: 'currency6',
  sub_total_amount: 'subTotalAmount6',
  handling_amount: 'handlingAmount6',
  shipping_amount: 'shippingAmount0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

