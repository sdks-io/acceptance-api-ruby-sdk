
# Tax Details

*This model accepts additional fields of type Object.*

## Structure

`TaxDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `String` | Optional | Indicates the amount of tax based on the `type` field as described in the table below:<br><br>**Constraints**: *Maximum Length*: `13` |
| `rate` | `String` | Optional | Rate of VAT or other tax for the order.<br><br>Example 0.040 (=4%)<br><br>Valid range: 0.01 to 0.99 (1% to 99%, with only whole percentage values accepted; values with additional<br>decimal places will be truncated)<br><br>**Constraints**: *Maximum Length*: `6` |
| `applied` | `TrueClass \| FalseClass` | Optional | Flag that indicates whether the tax amount (`travelInformation.autoRental.taxDetails.amount`) is<br>included in the request.<br><br>Possible values:<br><br>- `false`: tax amount is not included in the request.<br>- `true`:  tax amount is included in the request. |
| `exemption_code` | `String` | Optional | Status code for exemption from sales and use tax. This field is a pass-through, which means that<br>Visa Acceptance does not verify the value or modify it in any way before sending it to the processor.<br><br>**Constraints**: *Maximum Length*: `1` |
| `tax_type` | `String` | Optional | Different taxes the rental agency applies to the rental agreement such as tourist tax, airport tax, or rental tax.<br><br>**Constraints**: *Maximum Length*: `10` |
| `tax_summary` | `String` | Optional | Summary of all tax types<br><br>**Constraints**: *Maximum Length*: `12` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
tax_details = TaxDetails.new(
  amount: 'amount8',
  rate: 'rate4',
  applied: false,
  exemption_code: 'exemptionCode2',
  tax_type: 'taxType0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

