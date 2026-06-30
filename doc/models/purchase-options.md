
# Purchase Options

*This model accepts additional fields of type Object.*

## Structure

`PurchaseOptions`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `is_electronic_benefits_transfer` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether this transaction is an EBT transaction. Possible values:<br><br>- `true`<br>- `false`<br><br>#### PIN debit<br><br>Required field for EBT and EBT voucher transactions that use PIN debit credit or PIN debit purchase; otherwise, not used. |
| `type` | `String` | Optional | Flag that indicates an EBT voucher transaction. Possible value:<br><br>- `EBT_VOUCHER`: Indicates the PIN debit transaction is an EBT voucher.<br>- `BUY`<br>- `RENT`<br>- `BOOK`<br>- `SUBSCRIBE`<br>- `DOWNLOAD`<br>- `ORDER`<br>- `CONTINUE`<br><br>#### PIN debit<br><br>Required field for EBT voucher transactions that use PIN debit purchase; otherwise, not used.<br><br>**Constraints**: *Maximum Length*: `20` |
| `eligibility_indicator` | `String` | Optional | This field contains installment data defined by MasterCard.<br>Possible values:<br><br>- Y = eligible<br>- N = not eligile<br><br>**Constraints**: *Maximum Length*: `20` |
| `benefit_amount` | `String` | Optional | Workplace benefit amount.<br><br>**Constraints**: *Maximum Length*: `20` |
| `benefit_type` | `String` | Optional | Workplace benefit type.<br>Possible values:<br><br>- 70 = employee benefit<br>- 4T = transportation / transit<br>- 52 = general benefit<br>- 53 = meal voucher<br>- 54 = fuel<br>- 55 = ecological / sustainability<br>- 58 = philanthropy / patronage / consumption<br>- 59 = gift<br>- 5S = sport / culture<br>- 5T = book / education<br><br>**Constraints**: *Maximum Length*: `100` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
purchase_options = PurchaseOptions.new(
  is_electronic_benefits_transfer: false,
  type: 'type6',
  eligibility_indicator: 'eligibilityIndicator2',
  benefit_amount: 'benefitAmount8',
  benefit_type: 'benefitType2',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

