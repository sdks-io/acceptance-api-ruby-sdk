
# Purchase Options 1

*This model accepts additional fields of type Object.*

## Structure

`PurchaseOptions1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `eligibility_indicator` | `String` | Optional | This field contains installment data defined by MasterCard.<br>Possible values:<br><br>- Y = eligible<br>- N = not eligile<br><br>**Constraints**: *Maximum Length*: `20` |
| `type` | `String` | Optional | Data mapped received in response from MasterCard.<br>Possible values:<br><br>- 01 = Meal Voucher - Employee Nutrition Program<br>- 02 = Food Voucher - Employee Nutrition Program<br>- 03 = Culture Voucher - Worker's Culture Program<br>- 04 = Meal Voucher - Consolidation of Labor Laws<br>- 05 = Food Voucher - Consolidation of Labor Laws<br><br>**Constraints**: *Maximum Length*: `20` |
| `benefit_amount` | `String` | Optional | Workplace benefit amount.<br><br>**Constraints**: *Maximum Length*: `20` |
| `benefit_type` | `String` | Optional | Workplace benefit type.<br>Possible values:<br><br>- 70 = employee benefit<br>- 4T = transportation / transit<br>- 52 = general benefit<br>- 53 = meal voucher<br>- 54 = fuel<br>- 55 = ecological / sustainability<br>- 58 = philanthropy / patronage / consumption<br>- 59 = gift<br>- 5S = sport / culture<br>- 5T = book / education<br><br>**Constraints**: *Maximum Length*: `100` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
purchase_options1 = PurchaseOptions1.new(
  eligibility_indicator: 'eligibilityIndicator8',
  type: 'type0',
  benefit_amount: 'benefitAmount8',
  benefit_type: 'benefitType8',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

